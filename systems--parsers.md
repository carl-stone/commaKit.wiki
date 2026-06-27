# Data parsers

commaKit ingests methylation calls from three Oxford Nanopore callers (modkit, Dorado, and Megalodon) through dedicated parser functions that each normalize a caller-specific format into the same tidy per-site data frame. The `commaData()` constructor dispatches on the `caller` argument, parses each sample file independently, then merges the per-sample data frames into a single sites-by-samples matrix using `GenomicRanges::findOverlaps()`.

## Purpose

The parsers are the entry point for raw evidence in commaKit. They hide caller-specific file formats, coordinate systems, and count semantics behind a single shared schema so the rest of the package can treat every sample identically. Only the constructor calls the parsers directly; downstream functions work on the already-merged `commaData` object.

The parse-then-merge strategy means each file is parsed in isolation (with `min_coverage = 1`), the union of all sites across samples is taken, and the `min_coverage` threshold is applied after merging so a site absent from one sample is represented as `NA` rather than dropped.

## Key abstractions

| Abstraction | Description |
|-------------|-------------|
| Caller | The methylation caller that produced the input: `modkit` (default), `dorado`, or `megalodon`. Set via the `caller` argument to `commaData()`. |
| Shared parse schema | Every parser returns a `data.frame` with the same 10 columns: `chrom`, `position` (1-based), `strand`, `mod_type`, `motif`, `beta`, `coverage`, `mod_counts`, `canonical_counts`, `other_mod_counts`. Callers that lack a field store `NA`. |
| `mod_type` | Chemical modification: `6mA`, `5mC`, or `4mC`. Parsers map caller-specific codes to these canonical strings. |
| `motif` | Sequence context (e.g., `GATC`). modkit extracts it from the `mod_code` field; Dorado and Megalodon always return `NA` because their formats do not encode it. |
| `beta` | Proportion of reads called methylated, range 0 to 1. modkit computes it from authoritative counts; Dorado thresholds ML probabilities; Megalodon averages per-read probabilities. |
| Count fields | `mod_counts`, `canonical_counts`, `other_mod_counts`. Observed for modkit; Dorado reports mod/canonical from the ML threshold but no `other_mod_counts`; Megalodon reports all three as `NA` because it only provides probabilities. |
| `mod_code` | modkit compound field `code,motif,position` (e.g., `a,GATC,1`). The parser splits it to recover both the chemical code and the motif. |
| MM/ML tags | Dorado BAM tags encoding modified-base positions (MM, inter-base delta offsets) and modification likelihoods (ML, 0 to 255 scaled to 0 to 1). |
| Site universe | The union of all parsed sites across samples, built in the constructor and used as the row index for the merged assay matrices. |

## How it works

```mermaid
flowchart TD
    subgraph Caller files
        MK[modkit pileup BED<br/>18 columns, tab-separated]
        DR[Dorado BAM<br/>MM/ML tags + CIGAR]
        MG[Megalodon per-read BED<br/>7+ columns]
    end

    MK --> PM[".parseModkit()"]
    DR --> PD[".parseDorado()"]
    MG --> PG[".parseMegalodon()"]

    PM --> Schema[Shared parse schema<br/>10-column data.frame]
    PD --> Schema
    PG --> Schema

    Schema --> Merge[Site universe + findOverlaps merge<br/>commaData constructor]
    Merge --> Matrices[Assay matrices<br/>methylation, coverage, counts]
```

### modkit parser

`R/parse_modkit.R` reads a modkit `pileup` bedMethyl BED file (18 tab-separated columns). Key steps:

1. Read with `sep = "\t"` (not `sep = ""`) so blank required fields are preserved rather than collapsed by whitespace skipping. A missing required field is a hard error.
2. Map the `mod_code` compound field `code,motif,position` to a canonical `mod_type` via `.MODKIT_CODE_MAP` (`a` to `6mA`, `m` to `5mC`, `21839` to `4mC`) and extract the motif (part 2) when present.
3. Compute `beta` from authoritative count fields as `Nmod / Nvalid_cov`, not from the derived `fraction_modified` percentage column. Zero-coverage rows get `beta = 0`.
4. Populate `mod_counts = Nmod`, `canonical_counts = Ncanonical`, `other_mod_counts = Nother_mod`. These sum to `Nvalid_cov`, which is stored as `coverage`.
5. Filter by `min_coverage` and optional `mod_type`.

### Dorado parser

`R/parse_dorado.R` reads a Dorado-aligned BAM via `Rsamtools::scanBam`, decoding the MM and ML tags per read. `Rsamtools` is an optional (`Suggests`) dependency: `.parseDorado()` guards the call with `requireNamespace("Rsamtools", quietly = TRUE)` and stops with an install hint (`BiocManager::install('Rsamtools')`) when it is missing, so the modkit and Megalodon paths work without it installed. Key steps:

1. For each read, parse the CIGAR string (`.cigarToRefPos()`) into a read-to-reference position map. Soft-clipped (`S`) and inserted (`I`) bases get `NA` reference positions. Hard-clipped (`H`) bases are absent from the sequence.
2. Parse the MM tag (`.parseMmTag()`) into per-base modification calls. Each MM block has the form `base+code?,delta,delta,...` where deltas are inter-base offsets counting matching-base positions. The parallel ML values are scaled from 0 to 255 to 0 to 1, and a base is called modified when `ML/255 > 0.5`.
3. Map read positions to reference positions, drop calls whose read positions are unmappable (call-level drops), and skip reads entirely when CIGAR or tags are malformed (read-level skips).
4. Aggregate per site: `beta = n_mod / n_total`, `mod_counts = n_mod`, `canonical_counts = n_total - n_mod`. `other_mod_counts` is always `NA` because direct BAM parsing does not decompose non-target modification classes.
5. `motif` is always `NA`. Use `findMotifSites()` post-hoc if motif context is needed.

The recommended workflow for Dorado users is to run `modkit pileup` on the BAM first, then load the resulting BED with `caller = "modkit"`. Direct BAM parsing is provided as a convenience.

### Megalodon parser

`R/parse_megalodon.R` reads a Megalodon per-read modification BED (7+ columns, last column is `mod_prob`). Key steps:

1. Require an explicit `mod_type` argument because Megalodon files are modification-type-specific and do not encode the type in the file.
2. Group reads by genomic position with `stats::aggregate()` (no string keys), computing `beta` as the mean of per-read probabilities and `coverage` as the read count.
3. All three count columns are `NA` because this parser aggregates probabilities rather than observed calls. `motif` is always `NA`.

### Constructor merge

`R/commaData_constructor.R` orchestrates the parse-then-merge strategy:

1. Select the parser with `switch(caller)`.
2. Parse each sample with `min_coverage = 1` so low-coverage sites survive to the merge stage.
3. Build the site universe as the union of all sites, sorted by chrom, position, strand, mod_type, motif.
4. Optionally apply `expected_mod_contexts` to drop sites whose `mod_context` (`mod_type_motif`, falling back to `mod_type` when motif is `NA`) is not in the allow-list.
5. For each sample, align parsed rows to the site universe using `findOverlaps(type = "equal")` plus explicit `mod_type` and `motif` equality checks, then populate the `methylation`, `coverage`, `mod_counts`, `canonical_counts`, and `other_mod_counts` matrices.
6. Apply the real `min_coverage` threshold after merging: sites below threshold in a sample get `beta = NA` while coverage is preserved.
7. Attach `Seqinfo` from the validated genome input, load annotation, optionally locate motif sites with `findMotifSites()`, and record assay-layer provenance.

## Integration points

- **Constructor**: `commaData()` is the only caller of the parser functions. See [commaData container](systems--comma-data) for the S4 class, constructor, and accessors.
- **Genome utilities**: `R/genome_utils.R` provides `.validateGenomeInfo()` and `.loadGenomeSequences()` used by the constructor to build `Seqinfo` and by `findMotifSites()` to load sequences.
- **Annotation**: `R/load_annotation.R` provides `loadAnnotation()` called by the constructor when `annotation` is a file path.
- **Motif search**: `R/find_motif_sites.R` provides `findMotifSites()` called by the constructor when the `motif` argument is supplied. See [Site annotation](systems--annotation).
- **Architecture**: parsers feed the core `commaData` container described in [Architecture](overview--architecture).
- **User workflow**: parsers are the first stage of the end-to-end workflow described in [Analysis workflow](features--analysis-workflow).
- **Design rationale**: the single-schema and parse-then-merge choices are discussed in [Design decisions](background--design-decisions).

## Entry points for modification

- **Add a new caller**: create `R/parse_<caller>.R` returning the shared 10-column schema, register it in the `switch(caller)` block in `commaData()`, add the caller to the `match.arg` allowed values, and extend the assay-provenance `switch` blocks. Add `.emptyParseResult()` as the empty-file return value.
- **Change count semantics**: edit the relevant parser, then update the `count_provenance` and `other_count_provenance` switches in the constructor so `assay_provenance` records the new source correctly.
- **Add a mod_type**: add the code-to-type mapping in `.MODKIT_CODE_MAP` (modkit and Dorado share this map), add the value to `.VALID_MOD_TYPES`, and update validity checks and tests together.
- **Change the merge strategy**: edit the alignment loop in `commaData()`. Keep `findOverlaps()` with explicit `mod_type` and `motif` checks; do not align by row names or `site_key` strings.
- **Adjust min_coverage timing**: the parser call uses `min_coverage = 1` and the real threshold is applied after merging. Do not move the threshold into the parser without also updating the post-merge `NA` logic.

## Key source files

| File | Role |
|------|------|
| `R/parse_modkit.R` | modkit pileup bedMethyl parser, `.MODKIT_CODE_MAP`, `.emptyParseResult()` |
| `R/parse_dorado.R` | Dorado BAM parser, `.cigarToRefPos()`, `.parseMmTag()` |
| `R/parse_megalodon.R` | Megalodon per-read BED parser |
| `R/commaData_constructor.R` | `commaData()` constructor with parse-then-merge logic |
| `R/genome_utils.R` | `.validateGenomeInfo()`, `.loadGenomeSequences()`, `.makeSeqinfo()` |
| `R/load_annotation.R` | `loadAnnotation()` for GFF3 and BED annotation loading |
| `R/find_motif_sites.R` | `findMotifSites()` for genome-wide motif instance search |

## Contributors

- Carl
