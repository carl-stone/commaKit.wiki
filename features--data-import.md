# Data import

Active contributors: Carl Stone

Data import turns per-sample methylation caller output into a single `commaData` object. The `commaData()` constructor (`R/commaData_constructor.R`) parses each input file with a caller-specific parser, merges the per-sample tables into shared sites by samples matrices, and optionally attaches genome sizes, feature annotation, and motif site positions.

## Purpose

Take a named set of caller files plus a `colData` table and produce a validated `commaData` object whose rows are 1-bp genomic sites and whose columns are samples. Import is the only place where external formats (modkit BED, Dorado BAM, Megalodon BED) enter the package; every later capability reads the normalized object rather than the raw files.

## Key functions

| Function | File | Description |
|---|---|---|
| `commaData()` | `R/commaData_constructor.R` | Public constructor: validates inputs, parses each sample, merges sites, attaches genome/annotation/motif metadata |
| `.parseModkit()` | `R/parse_modkit.R` | Parses a modkit pileup bedMethyl file into a tidy per-site table |
| `.parseDorado()` | `R/parse_dorado.R` | Decodes Dorado BAM MM/ML tags into per-site beta and counts |
| `.parseMegalodon()` | `R/parse_megalodon.R` | Aggregates Megalodon per-read probabilities into per-site beta |
| `findMotifSites()` | `R/find_motif_sites.R` | Locates all instances of a sequence motif genome-wide on both strands |
| `loadAnnotation()` | `R/load_annotation.R` | Reads a GFF3 or BED file into a standardized feature `GRanges` |
| `.validateGenomeInfo()` | `R/genome_utils.R` | Coerces the `genome` argument into a named integer vector of chromosome sizes |

## How it works

`commaData()` uses a parse-then-merge strategy. It selects a parser from the `caller` argument, parses every file independently, builds the union of all sites, and aligns each sample's rows back onto that universe with `GenomicRanges::findOverlaps()`.

```mermaid
sequenceDiagram
    participant U as commaData()
    participant P as parser (modkit/dorado/megalodon)
    participant M as site merge
    participant G as genome / annotation / motif
    U->>P: parse each file (one per sample)
    P-->>U: tidy per-site data.frame
    U->>M: union of sites, sorted by chrom/pos/strand/mod_type/motif
    M->>M: findOverlaps(type = "equal") + mod_type/motif checks
    M-->>U: methylation, coverage, count matrices (NA where uncovered)
    U->>G: validate genome, load annotation, find motif sites
    G-->>U: Seqinfo + metadata slots
    U-->>U: assemble RangedSummarizedExperiment, validObject()
```

### The merge

Each parser returns a `data.frame` with columns `chrom`, `position` (1-based), `strand`, `mod_type`, `motif`, `beta`, `coverage`, and the count columns. The constructor takes the unique union of `(chrom, position, strand, mod_type, motif)` across samples, sorts it, and constructs a 1-bp `GRanges` site universe. For each sample it aligns parsed rows to the universe with `findOverlaps(type = "equal")`, then keeps only hits where both `mod_type` and `motif` match (the same position can carry more than one modification type). Sites missing from a sample stay `NA`. After the merge, beta values are set to `NA` wherever coverage is below `min_coverage`, while the coverage value itself is preserved. Sites are never aligned by `site_key` strings; see [Sites and mod_context](primitives--sites-and-mod-context).

### modkit parser

`.parseModkit()` (`R/parse_modkit.R`) reads the 18-column modkit pileup bedMethyl format as tab-separated text. The `mod_code` field is compound, for example `a,GATC,1`: part one is the modification code (`a` -> `6mA`, `m` -> `5mC`, `21839` -> `4mC`) and part two is the sequence context motif (`GATC`), which becomes `rowData$motif`. Older modkit files with no comma yield `motif = NA`. Beta is computed from the authoritative count fields as `Nmod / Nvalid_cov`, not from the derived `fraction_modified` percentage column. The count fields map to assays as `mod_counts = Nmod`, `canonical_counts = Ncanonical`, and `other_mod_counts = Nother_mod`, with `coverage = Nvalid_cov` as the denominator.

### Dorado parser

`.parseDorado()` (`R/parse_dorado.R`) reads an aligned BAM with `Rsamtools::scanBam()` and decodes the MM and ML tags per read. The MM tag lists which bases carry modifications using inter-base delta offsets; the parallel ML tag gives modification probabilities scaled 0 to 255. A base is called modified when its ML probability exceeds 0.5. A single BAM can carry 6mA, 5mC, and 4mC simultaneously because each MM block names its own modification code, decoded through the same code map as the modkit parser. CIGAR strings map read positions to reference coordinates; soft-clipped, hard-clipped, and inserted bases are excluded. Per site, `beta = n_mod / n_total`, `mod_counts` is the modified-read count, `canonical_counts` is the remainder, `other_mod_counts` is `NA`, and `motif` is always `NA` because MM/ML tags do not encode sequence context. The recommended path for most users is to run `modkit pileup` on the Dorado BAM first and import the resulting BED with `caller = "modkit"`.

### Megalodon parser

`.parseMegalodon()` (`R/parse_megalodon.R`) handles the legacy per-read BED format. Because Megalodon files are modification-type specific and do not name the type in the file, `mod_type` must be supplied explicitly or the parser errors. It aggregates per-read modification probabilities by genomic position: `beta` is the mean of the per-read probabilities and `coverage` is the number of reads. The count assays (`mod_counts`, `canonical_counts`, `other_mod_counts`) and `motif` are all `NA` because the parser averages probabilities rather than counting observed calls.

### Genome, annotation, and motif inputs

The `genome` argument accepts four forms, normalized by `.validateGenomeInfo()` (`R/genome_utils.R`): a named integer vector of chromosome sizes (for example `c(chr1 = 4641652L)`), a path to a FASTA file, a Biostrings `DNAStringSet`, or a `BSgenome` object. Genome info is restricted to chromosomes present in the data, and chromosomes missing from `genome` but present in the data raise an error. Attached chromosomes are marked circular by default through `.makeSeqinfo()`, matching the bacterial-genome assumption. Passing a `DNAString` (the result of indexing a `BSgenome` with `$`) is rejected with guidance.

The `annotation` argument accepts a pre-built `GRanges` or a file path passed to `loadAnnotation()` (`R/load_annotation.R`), which reads GFF3 or BED via `rtracklayer` and standardizes `feature_type` and `name` columns. The `motif` argument triggers `findMotifSites()` (`R/find_motif_sites.R`), which searches both strands genome-wide for a IUPAC motif and stores all instances in the `motifSites` metadata slot. Motif search needs sequence data, so a named integer vector for `genome` produces a warning and no motif sites.

### Site selection arguments

`mod_type` restricts which modification types are retained. `expected_mod_contexts` is a named list (for example `list("6mA" = "GATC", "5mC" = c("CCWGG", "CCGG"))`) that drops any site whose `mod_context` (`paste(mod_type, motif, sep = "_")`) does not match a listed type and motif. For `NA`-motif callers the context falls back to just the modification type, so include `NA` in the motif vector (for example `list("6mA" = NA)`) to keep those sites. `min_coverage` (default 5) sets beta to `NA` below the threshold, and `caller` selects the parser (`"modkit"`, `"dorado"`, or `"megalodon"`).

## Integration points

Import produces the object consumed by every other capability. The merge stores assay provenance and default roles in `metadata(object)$assay_provenance` and `metadata(object)$assay_defaults`, recording that probability-only callers leave count assays unavailable. The resulting object structure is documented on the [commaData](primitives--commadata) page, and the full argument reference is in [Configuration](reference--configuration). Downstream, [Quality control](features--quality-control) inspects coverage and beta distributions, and [Site annotation](features--site-annotation) consumes the optional annotation slot.

## Entry points for modification

To support a new caller, add a `parse<Caller>()` function in a new `R/parse_*.R` file that returns the shared tidy schema (`chrom`, `position`, `strand`, `mod_type`, `motif`, `beta`, `coverage`, and the three count columns, using `.emptyParseResult()` for empty input), then register it in the `switch()` on `caller` inside `commaData()` and add the matching `assay_provenance` records. To change how genome inputs are accepted, edit `.validateGenomeInfo()` in `R/genome_utils.R`. See [Design decisions](background--design-decisions) for the rationale behind position-based merging.

## Key source files

| File | Role |
|---|---|
| `R/commaData_constructor.R` | Constructor, parse-then-merge orchestration, metadata assembly |
| `R/parse_modkit.R` | modkit pileup bedMethyl parser and code-to-type map |
| `R/parse_dorado.R` | Dorado BAM MM/ML tag decoder and CIGAR mapping |
| `R/parse_megalodon.R` | Legacy Megalodon per-read aggregation |
| `R/genome_utils.R` | Genome input validation and `Seqinfo` construction |
| `R/find_motif_sites.R` | Genome-wide motif search |
| `R/load_annotation.R` | GFF3/BED annotation loader |
