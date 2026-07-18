# Data import

Active contributors: carl-stone

## Purpose

Data import is the on-ramp into commaKit. The `commaData()` constructor ingests
one methylation-calling output file per sample, normalizes each caller's format
into a shared per-site schema, merges the samples into a single sites x samples
object, and optionally attaches genome size information, feature annotation, and
genome-wide motif positions. The result is a validated
[`commaData`](primitives--commadata) object that every downstream
analysis consumes.

Three callers are supported through a common parse-then-merge pipeline:

- modkit `pileup` bedMethyl (primary path) - see [modkit parser](features--data-import--modkit)
- Dorado aligned BAM with MM/ML tags - see [Dorado parser](features--data-import--dorado)
- Megalodon per-read BED (legacy) - see [Megalodon parser](features--data-import--megalodon)

## Directory layout

All import logic lives in `R/`:

- `R/commaData_constructor.R` - the `commaData()` constructor and the
  parse-then-merge orchestration.
- `R/parse_modkit.R` - `.parseModkit()` bedMethyl parser.
- `R/parse_dorado.R` - `.parseDorado()` BAM/MM-ML parser plus CIGAR and tag
  helpers.
- `R/parse_megalodon.R` - `.parseMegalodon()` legacy per-read parser.
- `R/genome_utils.R` - genome validation and `Seqinfo` construction.
- `R/load_annotation.R` - `loadAnnotation()` for GFF3/BED feature files.
- `R/find_motif_sites.R` - `findMotifSites()` motif search.

## Key abstractions

| Abstraction | Where | Role |
|---|---|---|
| `commaData()` | `R/commaData_constructor.R` | Public constructor. Validates inputs, dispatches a parser, merges samples, attaches genome/annotation/motif metadata. |
| Parser functions | `R/parse_modkit.R`, `R/parse_dorado.R`, `R/parse_megalodon.R` | Each returns a tidy per-site `data.frame` with a fixed schema (see below). Selected via the `caller` argument. |
| Shared parse schema | `.emptyParseResult()` in `R/parse_modkit.R` | Columns `chrom`, `position` (1-based), `strand`, `mod_type`, `motif`, `beta`, `coverage`, `mod_counts`, `canonical_counts`, `other_mod_counts`. |
| Site universe | `R/commaData_constructor.R` | The unique, sorted union of `chrom/position/strand/mod_type/motif` across all samples; becomes `rowRanges()`. |
| `expected_mod_contexts` filter | `R/commaData_constructor.R` | Optional drop of unexpected `mod_type` x `motif` combinations at construction. |
| `.validateGenomeInfo()` / `.makeSeqinfo()` | `R/genome_utils.R` | Coerce genome inputs to a named integer vector and build a circular-by-default `Seqinfo`. |
| `loadAnnotation()` | `R/load_annotation.R` | Read GFF3/BED into a standardized annotation `GRanges`. |
| `findMotifSites()` | `R/find_motif_sites.R` | Locate all instances of a sequence motif genome-wide on both strands. |

## The `commaData()` interface

```r
commaData(
  files,                       # named character vector: sample_name -> file path
  colData,                     # data.frame; requires sample_name, replicate
  genome = NULL,               # named int vector, FASTA path, DNAStringSet, or BSgenome
  annotation = NULL,           # GFF3/BED path or a pre-loaded GRanges
  mod_type = NULL,             # optional filter: retain only these mod types
  motif = NULL,                # optional motif to locate genome-wide (needs sequence data)
  expected_mod_contexts = NULL,# optional named list dropping unexpected mod_type x motif
  min_coverage = 5L,           # depth threshold; below-threshold beta set to NA
  caller = "modkit"            # "modkit" | "dorado" | "megalodon"
)
```

Input contract highlights:

- `names(files)` must exactly match `colData$sample_name` (no missing, no
  extra); otherwise construction stops.
- `caller` selects the parser (`match.arg`). Valid modification types are
  `6mA`, `5mC`, `4mC` (`.VALID_MOD_TYPES` in `R/commaData_class.R`).
- `expected_mod_contexts` must be a named list keyed by valid mod types whose
  values are motif strings, e.g. `list("6mA" = "GATC", "5mC" = c("CCWGG",
  "CCGG"))`. For NA-motif callers (Dorado, Megalodon) include `NA` in the motif
  vector to keep those sites, e.g. `list("6mA" = NA)`.
- Genome chromosome names must match the chromosomes found in the methylation
  data. A chromosome present in the data but absent from `genome` is a hard
  error; chromosomes present only in `genome` are dropped with a message.
- `min_coverage` does not delete merged sites; it sets `beta` to `NA` in any
  sample whose coverage is below the threshold (coverage is preserved).

## How it works

The constructor runs a parse-then-merge strategy. Each file is parsed
independently with a temporary `min_coverage = 1L`; the caller-facing
`min_coverage` is applied only after all samples are aligned, so a site can
carry coverage in one sample and `NA` beta in another.

```mermaid
flowchart TD
    A["files + colData"] --> B["validate inputs<br/>(files match colData,<br/>caller, expected_mod_contexts)"]
    B --> C{caller}
    C -->|modkit| D[".parseModkit()"]
    C -->|dorado| E[".parseDorado()"]
    C -->|megalodon| F[".parseMegalodon()"]
    D --> G["per-sample tidy data.frame<br/>(shared schema)"]
    E --> G
    F --> G
    G --> H["build site universe<br/>unique chrom/position/strand/mod_type/motif"]
    H --> I{expected_mod_contexts?}
    I -->|yes| J["drop unexpected mod_type x motif"]
    I -->|no| K["align each sample by<br/>findOverlaps(type='equal')<br/>+ mod_type/motif check"]
    J --> K
    K --> L["fill methylation / coverage /<br/>mod_counts / canonical_counts /<br/>other_mod_counts matrices"]
    L --> M["apply min_coverage:<br/>beta = NA where coverage < threshold"]
    M --> N["validate genome, restrict to<br/>data chromosomes, attach Seqinfo"]
    N --> O["loadAnnotation() + findMotifSites()<br/>into metadata"]
    O --> P["new('commaData', rse) + validObject()"]
```

Alignment never uses row names or display strings. Sites are matched with
`GenomicRanges::findOverlaps(..., type = "equal")` and then confirmed by
explicit `mod_type` equality and motif equality (both-NA or both-known-equal).
Duplicate site identities from a parser, or an ambiguous multi-match, stop
construction rather than letting the last write win.

## Genome, annotation, and motif loading

- Genome: `.validateGenomeInfo()` (`R/genome_utils.R`) accepts a named integer
  vector, a FASTA path, a `DNAStringSet`, or a `BSgenome` object and returns a
  named integer vector of chromosome sizes. `.makeSeqinfo()` builds a
  `GenomeInfoDb::Seqinfo` with `isCircular = TRUE` for every chromosome,
  matching the bacterial-genome default; edit `seqinfo(rowRanges(object))`
  afterward for linear chromosomes. Genome sizes always come from
  `Seqinfo`/`seqlengths`, never hardcoded organisms.
- Annotation: a `GRanges` is used as-is; a path is read by `loadAnnotation()`
  (`R/load_annotation.R`), which detects `.gff/.gff3` vs `.bed` (optionally
  compressed) via `rtracklayer::import()` and standardizes `feature_type` and
  `name` metadata columns. The result is stored in
  `metadata(object)$annotation`. See [annotateSites feature mapping](features--annotation).
- Motif: `findMotifSites()` (`R/find_motif_sites.R`) requires sequence data
  (FASTA path, `DNAStringSet`, or `BSgenome`). Passing a named integer vector
  as `genome` while requesting a `motif` emits a warning and skips the motif
  search. Palindromic motifs (for example `GATC`) are placed on both strands at
  each hit; results land in `metadata(object)$motifSites`. This genome-wide
  `motifSites` slot is distinct from per-site `rowData(object)$motif`, which the
  modkit parser extracts from the `mod_code` field.

## Integration points

- Produces a [`commaData`](primitives--commadata) object with assays
  `methylation`, `coverage`, `mod_counts`, `canonical_counts`,
  `other_mod_counts`, plus `assay_defaults` and `assay_provenance` metadata.
- Genome `Seqinfo` feeds sliding-window and regional summaries that need
  chromosome lengths.
- Annotation feeds [annotateSites feature mapping](features--annotation).
- See [system architecture](overview--architecture) for where import
  sits in the overall flow, and [install and first analysis](overview--getting-started)
  for a worked example.

## Entry points for modification

- To support a new caller, add a `.parseX()` returning the shared schema and
  register it in the `switch()` inside `commaData()` (`R/commaData_constructor.R`).
- To change how sites are considered identical, edit the site-universe columns
  and the `findOverlaps` + `mod_type`/motif checks in `R/commaData_constructor.R`.
- To change coverage handling, adjust the post-merge `min_coverage` masking in
  `R/commaData_constructor.R`.
- To add annotation formats, extend `.annotationFileExt()` and
  `.standardizeAnnotationMcols()` in `R/load_annotation.R`.

## Key source files

| File | Responsibility |
|---|---|
| `R/commaData_constructor.R` | `commaData()` constructor, parse-then-merge, filters, genome/annotation/motif attachment. |
| `R/parse_modkit.R` | modkit bedMethyl parser and shared empty-result schema. |
| `R/parse_dorado.R` | Dorado BAM MM/ML parser, CIGAR mapping, tag decoding. |
| `R/parse_megalodon.R` | Legacy Megalodon per-read parser. |
| `R/genome_utils.R` | Genome validation and `Seqinfo` construction. |
| `R/load_annotation.R` | GFF3/BED annotation loading. |
| `R/find_motif_sites.R` | Genome-wide motif search. |

See also: [field reference](reference--data-models).
