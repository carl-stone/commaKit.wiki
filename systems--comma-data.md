# commaData container

`commaData` is the central S4 data container for commaKit, extending `RangedSummarizedExperiment` to store genome-wide bacterial methylation data from Oxford Nanopore sequencing. Every commaKit analysis function accepts and returns this single object type, so the analysis pipeline is a chain of transformations on one container. This page documents the class definition, validity checks, the constructor's parse-then-merge strategy, accessor functions, and the `show` method.

## Purpose

`commaData` exists to provide one modification-type agnostic container that holds methylation evidence (beta values, coverage, raw counts), per-site genomic metadata (`mod_type`, `motif`), per-sample metadata, genome size information, genomic annotation, motif site positions, and analysis results in a single Bioconductor-style object. By storing genomic sites in `rowRanges()` as 1-bp `GRanges`, it gains alignment-by-overlap semantics for free, and by extending `RangedSummarizedExperiment` it inherits subsetting, `assay()`, `rowData()`, `colData()`, and `rowRanges()` accessors without redefining them.

## Directory layout

The container is split across three implementation files plus the package documentation file:

| File | Role |
|---|---|
| `R/commaData_class.R` | Class definition, `setValidity`, `show` method, allowed mod-type constant `.VALID_MOD_TYPES` |
| `R/commaData_constructor.R` | Exported `commaData()` constructor implementing the parse-then-merge strategy |
| `R/accessors.R` | Accessor generics and methods, subsetting, `filterSites()`, internal mod-context helpers |
| `R/commaKit-package.R` | Package-level documentation and global variables |

## Key abstractions

| Abstraction | Location in object | Type | Notes |
|---|---|---|---|
| `commaData` S4 class | `R/commaData_class.R` | S4 class extending `RangedSummarizedExperiment` | No additional slots; all extension data lives in `metadata()` |
| Genomic sites | `rowRanges(object)` | `GRanges` of 1-bp ranges | One row per methylation site |
| `mod_type` | `mcols(rowRanges(object))$mod_type` | factor with levels `c("4mC", "5mC", "6mA")` | Enforces valid values at the data structure level |
| `motif` | `mcols(rowRanges(object))$motif` | character | Sequence context (e.g., `"GATC"`); `NA` for Dorado/Megalodon |
| `mod_context` | computed via `.computeModContext()` | character | `paste(mod_type, motif, sep = "_")`, falls back to `mod_type` when motif is `NA` |
| `methylation` assay | `assay(object, "methylation")` | numeric matrix | Beta values in `[0, 1]`; `NA` where coverage below `min_coverage` |
| `coverage` assay | `assay(object, "coverage")` | integer matrix | Read depth per site per sample |
| `mod_counts` / `canonical_counts` / `other_mod_counts` | `assay(object, ...)` | integer matrix | Available when caller reports counts; `NA` for probability-only callers |
| Sample metadata | `colData(object)` | `DataFrame` | Requires `sample_name` and `replicate`; optional `condition` |
| Genome sizes | `seqinfo(rowRanges(object))` | `Seqinfo` | Accessed via `seqlengths(object)`; never hardcoded organisms |
| Annotation | `metadata(object)$annotation` | `GRanges` | Loaded from GFF3/BED at construction or via `loadAnnotation()` |
| Motif sites | `metadata(object)$motifSites` | `GRanges` | Genome-wide motif instances from `findMotifSites()` |
| Caller | `metadata(object)$caller` | character | `"modkit"`, `"megalodon"`, or `"dorado"` |
| `min_coverage` | `metadata(object)$min_coverage` | integer | Threshold applied post-merge to set beta `NA` |
| Assay provenance | `metadata(object)$assay_provenance` | named list | Per-layer type, source, parent assays, method; see [assay and result layers](systems--assay-and-result-layers) |
| DM results | `metadata(object)$diffMethyl_results` | named list | Named result layers; see [differential methylation](systems--differential-methylation) |

## How it works

### Class definition and validity

`commaData` adds no new slots to `RangedSummarizedExperiment`. All extension data is stored in `metadata()`, which keeps the class compatible with `SummarizedExperiment` subsetting and serialization while letting commaKit carry annotation, motif sites, caller identity, assay provenance, and result layers.

The `setValidity("commaData", ...)` method in `R/commaData_class.R` enforces the container's invariants at every `validObject()` call:

- **Required rowRanges mcols**: `mod_type` and `motif` must be present in `mcols(rowRanges(object))`.
- **1-bp ranges**: every range in `rowRanges(object)` must have width 1, since downstream code treats each row as a single position.
- **`mod_type` factor**: must be a factor whose levels and values are in `.VALID_MOD_TYPES` (`c("6mA", "5mC", "4mC")`). Validation is delegated to `.checkModTypeValues()`, the single source of truth for valid mod types.
- **`motif` type**: must be a character vector (`NA` allowed).
- **Required colData columns**: `sample_name` and `replicate` must be present.
- **Required assays**: `methylation` and `coverage` must be in `assayNames(object)`.
- **Assay value invariants**: beta values in `[0, 1]` or `NA`; coverage and count assays contain non-negative integer-like values or `NA`.
- **Count arithmetic**: when `mod_counts`, `canonical_counts`, and `coverage` are all present, `mod_counts + canonical_counts + other_mod_counts` must be `<= coverage`. For modkit pileup, `coverage` is the valid denominator.

### Constructor parse-then-merge strategy

The exported `commaData()` constructor in `R/commaData_constructor.R` parses one or more per-sample caller files, merges them into a sites x samples matrix representation, attaches genome information, optional annotation, and optional motif site positions, records assay provenance, then validates the result. The constructor dispatches on the `caller` argument to one of three parsers (see [parsers](systems--parsers)).

```mermaid
flowchart TD
    A[Named files vector + colData] --> B{caller}
    B -->|modkit| P1[.parseModkit]
    B -->|dorado| P2[.parseDorado]
    B -->|megalodon| P3[.parseMegalodon]
    P1 --> L[Parse each sample independently]
    P2 --> L
    P3 --> L
    L --> U[Build site universe: unique union of chrom/position/strand/mod_type/motif]
    U --> F{expected_mod_contexts?}
    F -->|provided| FC[Filter sites by allowed mod_context values]
    F -->|NULL| G
    FC --> G[Build GRanges of 1-bp site universe with mod_type factor + motif mcols]
    G --> M[Align each sample via findOverlaps with mod_type and motif equality]
    M --> MR[Fill methylation, coverage, mod_counts, canonical_counts, other_mod_counts matrices]
    MR --> CV[Apply min_coverage: set beta NA where coverage below threshold]
    CV --> GI[Validate genome info and attach Seqinfo to rowRanges]
    GI --> ANN[Load optional annotation GRanges]
    ANN --> MOT[Find optional motif sites via findMotifSites]
    MOT --> RSE[Assemble RangedSummarizedExperiment]
    RSE --> CD[new commaData from RSE]
    CD --> MD[Store annotation, motifSites, caller, min_coverage, assay_provenance in metadata]
    MD --> V[validObject]
    V --> Z[Return commaData]
```

Key correctness points in the merge:

- Sites are identified by `chrom`, `position`, `strand`, `mod_type`, and `motif` together. The same genomic coordinate can carry multiple modification types.
- Alignment uses `GenomicRanges::findOverlaps(df_gr, site_gr, type = "equal")` plus explicit `mod_type` and `motif` equality checks. Sites are never aligned by row names or by the display-only `site_key` string.
- Parser output must be unique per site identity; duplicate rows for a sample raise an informative error rather than silently letting the last duplicate win.
- Ambiguous matches (one parsed row matching multiple site-universe rows) raise an error.
- `min_coverage` is applied after merging so the coverage matrix retains the true read depth while the beta matrix is masked to `NA` below the threshold.
- Genome info is restricted to chromosomes present in the data and fails clearly when methylation files contain chromosomes absent from the supplied genome.
- Assay-layer provenance is recorded per caller, distinguishing observed counts (modkit), probability-threshold-derived counts (Dorado), and unavailable counts (Megalodon).

### Accessor functions

Accessors in `R/accessors.R` fall into four groups.

**Assay accessors** wrap `SummarizedExperiment::assay()` with package-specific names that avoid overloading Bioconductor generics:

| Accessor | Returns | Notes |
|---|---|---|
| `methylation(object)` | numeric matrix | Beta values, `NA` below `min_coverage` |
| `siteCoverage(object)` | integer matrix | Replaces deprecated `coverage(commaData)` to avoid clashing with `IRanges::coverage()` |
| `modCounts(object)` | integer matrix | Errors if assay absent |
| `canonicalCounts(object)` | integer matrix | Errors if assay absent |
| `otherModCounts(object)` | integer matrix | Errors if assay absent |
| `assayProvenance(object)` | named list | Per-layer source and method metadata |

**Metadata accessors** expose stored fields from `metadata(object)` and `colData(object)`:

| Accessor | Returns |
|---|---|
| `sampleInfo(object)` | plain `data.frame` of `colData` |
| `siteInfo(object)` | `DataFrame` with `chrom`, `position`, `strand`, mcols, computed `mod_context`, and display-only `site_key` |
| `modTypes(object)` | sorted unique `mod_type` values |
| `motifs(object)` | sorted unique non-`NA` motif strings |
| `modContexts(object)` | sorted unique `mod_context` strings via `.computeModContext()` |
| `genomeSizes(object)` | named integer vector from `seqlengths(object)`, or `NULL` |
| `caller(object)` | caller string, or `NA_character_` for legacy objects |
| `minCoverage(object)` | integer threshold, or `NA_integer_` for legacy objects |
| `annotation(object)` | `GRanges` from `metadata(object)$annotation` |
| `motifSites(object)` | `GRanges` from `metadata(object)$motifSites` |

**Subsetting**: `[` delegates to `SummarizedExperiment`'s bracket method, re-wraps as `commaData`, and slices `diffMethyl_result_layers` consistently with the retained rows. `filterSites()` provides convenience filters by `mod_type`, `condition`, `chrom`, `motif`, and `mod_context`, with validation delegated to `.applySiteFilters()`. The deprecated `subset.commaData()` is retained for backward compatibility and warns users to call `filterSites()` instead.

**Compatibility wrappers**: `coverage(commaData)` and `genome(commaData)` remain exported but are deprecated in favor of `siteCoverage()` and `genomeSizes()` respectively, because the generic names collide with `IRanges::coverage()` and `GenomeInfoDb::genome()` semantics.

### show method

`setMethod("show", "commaData", ...)` in `R/commaData_class.R` prints a compact one-line-per-field summary: site and sample counts, present `mod_type` values, present `motif` strings (or "not available" when all `NA`), present `mod_context` values, conditions, genome chromosome count and total bp, annotation feature count, motif site count, caller, and `min_coverage`. The genome summary uses `seqlengths(object)` directly, reinforcing the contract that genome sizes come from `Seqinfo` rather than hardcoded organisms.

## Integration points

- **Parsers**: the constructor dispatches to `.parseModkit`, `.parseDorado`, or `.parseMegalodon`. See [parsers](systems--parsers).
- **Assay and result layers**: assay provenance and DM result layers are recorded in `metadata()` and surfaced by `assayLayers()` and `resultLayers()`. See [assay and result layers](systems--assay-and-result-layers).
- **Differential methylation**: `diffMethyl()` consumes assays and stores results in `metadata(object)$diffMethyl_results`, grouped by `mod_context`. See [differential methylation](systems--differential-methylation).
- **Annotation**: `annotateSites()` adds list-columns to `mcols(rowRanges(object))` without collapsing to a single closest feature.
- **Logging and error tracking**: the constructor is the package's only instrumented production path. It emits structured progress events (`commaData_construct_started`, `sample_parse_started`/`sample_parse_finished`, `expected_mod_contexts_sites_dropped`, `commaData_construct_finished`) and wraps each `parser_fn()` call in `withCallingHandlers()` so parse failures are reported with caller, sample, file, and `min_coverage` context. Both are opt-in. See [logging and error tracking](systems--logging).
- **Architecture overview**: the container's position in the overall pipeline is documented in [architecture](overview--architecture).
- **Glossary**: domain terms such as `mod_context`, `motif`, and `site_key` are defined in [glossary](overview--glossary).
- **Schema reference**: a compact class schema is available in [data models](reference--data-models).

## Entry points for modification

- **Add a new assay**: register a default in `metadata(object)$assay_defaults` and an `assay_provenance` record via `.makeAssayLayerRecord()` inside the constructor, then add an accessor in `R/accessors.R` and a validity rule in `setValidity("commaData", ...)` in `R/commaData_class.R`.
- **Add a new modification type**: extend `.VALID_MOD_TYPES` in `R/commaData_class.R`; `.checkModTypeValues()` and the `mod_type` factor levels enforce it automatically.
- **Change merge semantics**: edit the `findOverlaps` alignment block in `R/commaData_constructor.R`, preserving the `mod_type`/`motif` equality checks. Do not align by row names or `site_key`.
- **Add a metadata field**: store it in `metadata(object)` in the constructor and expose it via a new accessor generic in `R/accessors.R`.
- **Update validity rules**: edit `setValidity("commaData", ...)` in `R/commaData_class.R` and update tests in the corresponding testthat file together with accessors and docs.
- **Change `show` output**: edit the `show` method in `R/commaData_class.R`.

## Key source files

| File | Path |
|---|---|
| Class definition, validity, show | `R/commaData_class.R` |
| Constructor | `R/commaData_constructor.R` |
| Accessors, subsetting, filterSites | `R/accessors.R` |
| Package-level documentation | `R/commaKit-package.R` |

## Contributors

- Carl (active)

## See also

- [Architecture](overview--architecture)
- [Assay and result layers](systems--assay-and-result-layers)
- [Parsers](systems--parsers)
- [Differential methylation](systems--differential-methylation)
- [Logging and error tracking](systems--logging)
- [Glossary](overview--glossary)
- [Data models](reference--data-models)
