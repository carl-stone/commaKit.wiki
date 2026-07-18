# Accessors and filtering

Active contributors: carl-stone

## Purpose

commaKit stores all methylation data in a single S4 object, `commaData`, that
extends `RangedSummarizedExperiment`. Sites live in `rowRanges()` as 1-bp
`GRanges`, samples live in `colData()`, and measurements live in named assays.
The accessor surface gives users typed, stable entry points to that data
without touching the underlying slots directly, and the filtering functions
provide site/sample selection that keeps every assay, row-range, and result
layer consistent. This page documents the exported accessors, the flat
`siteInfo()` DataFrame, the `site_key` display label, the `siteCoverage()` vs
deprecated `coverage()` distinction, and how to subset with `filterSites()` and
`[`.

## Directory layout

All accessor and filtering code is defined in the R source directory.

| Path | Role |
|---|---|
| `R/accessors.R` | Assay, metadata, mod-type/context, genome/annotation/motif accessors; `siteInfo()`; `[` subsetting; `filterSites()`; deprecated `coverage()` and `subset.commaData()`; internal filter planner |
| `R/assay_layers.R` | `assayLayers()` registry and layer defaults |
| `R/result_layers.R` | `resultLayers()` registry of named `diffMethyl()` runs |

## Key abstractions

### Assay accessors

Each assay is a sites x samples matrix. Rows are methylation sites, columns are
samples.

| Accessor | Assay | Returns |
|---|---|---|
| `methylation(object)` | `methylation` | Numeric beta matrix (0-1); `NA` below the `min_coverage` threshold |
| `siteCoverage(object)` | `coverage` | Integer read-depth matrix |
| `modCounts(object)` | `mod_counts` | Integer counts of reads called as the target modification |
| `canonicalCounts(object)` | `canonical_counts` | Integer counts of reads called canonical/unmodified |
| `otherModCounts(object)` | `other_mod_counts` | Integer counts of reads called as a non-target modification |

The count assays (`modCounts()`, `canonicalCounts()`, `otherModCounts()`) error
with an informative message if the assay is absent, which happens for objects
created before raw count assays were added or for probability-only callers. All
of these are defined in `R/accessors.R`.

### Site and sample metadata accessors

| Accessor | Returns |
|---|---|
| `siteInfo(object)` | Flat `DataFrame`, one row per site (see below) |
| `sampleInfo(object)` | Plain `data.frame` of `colData()`, one row per sample; always has `sample_name` and `replicate` |

### Modification type and context accessors

| Accessor | Returns |
|---|---|
| `modTypes(object)` | Sorted unique `mod_type` values, e.g. `c("5mC", "6mA")` |
| `motifs(object)` | Sorted unique non-`NA` motif strings, e.g. `c("CCWGG", "GATC")`; `character(0)` for Dorado-only data |
| `modContexts(object)` | Sorted unique `mod_context` strings, e.g. `c("5mC_CCWGG", "6mA_GATC")` |

`mod_context` is the composite `paste(mod_type, motif, sep = "_")` when motif is
known, or just `mod_type` when motif is `NA` (Dorado/Megalodon). See
[the commaData S4 class](primitives--commadata) for how these fields are
stored.

### Genome, annotation, and motif accessors

| Accessor | Returns |
|---|---|
| `genomeSizes(object)` | Named integer vector of chromosome lengths from `seqlengths(object)`, or `NULL` |
| `genome(object)` | Compatibility method returning the same size vector as `genomeSizes()` |
| `annotation(object)` | `GRanges` of genomic features loaded at construction, or an empty `GRanges` |
| `motifSites(object)` | `GRanges` of all genome motif instances from `findMotifSites()`, or an empty `GRanges` |
| `caller(object)` | Caller name string (`"modkit"`, `"dorado"`, `"megalodon"`), or `NA` |
| `minCoverage(object)` | Integer coverage threshold applied at construction, or `NA_integer_` |

`genomeSizes()` is the package-specific name for chromosome lengths;
`genome(commaData)` is a compatibility method preserving the historical
size-vector behavior, distinct from `GenomeInfoDb::genome()` build metadata.

### Layer registries

| Accessor | Returns |
|---|---|
| `assayLayers(object)` | `DataFrame`, one row per assay, with role, type, source, default status, parent assays, method, timestamp, and package version |
| `assayProvenance(object)` | Named `list` describing how assay matrices were produced |
| `resultLayers(object)` | `DataFrame`, one row per named `diffMethyl()` result run |

`assayLayers()` (in `R/assay_layers.R`) treats raw evidence assays as canonical
and represents derived transformations as explicitly named layers rather than
in-place mutations. `resultLayers()` (in `R/result_layers.R`) lets multiple
analysis runs coexist under distinct names. See [Assay layers](primitives--assay-layers)
and [Result layers](primitives--result-layers).

## How it works

### siteInfo flat DataFrame

`siteInfo()` reconstructs a flat, one-row-per-site `DataFrame` from the
`rowRanges()` `GRanges`. It combines the genomic coordinates
(`chrom`, `position`, `strand`) with the mcols columns
(`mod_type`, `motif`, plus any annotation or result columns), then adds two
computed columns:

- `mod_context`, computed via `.computeModContext(mod_type, motif)` when both
  fields are present and `mod_context` is not already a column.
- `site_key`, a human-readable label of the fixed form
  `chrom:position:strand:mod_type:motif`, for example `chr1:512:+:6mA:GATC`.

The `site_key` is computed on demand purely for display. It is not an alignment
key: site alignment across objects uses `GenomicRanges::findOverlaps()` plus
explicit `mod_type`/motif checks, never the `site_key` string. See
[the field reference](reference--data-models) for column-level detail.

```mermaid
flowchart LR
  RR["rowRanges() GRanges<br/>chrom / position / strand"] --> SI["siteInfo() DataFrame"]
  MC["mcols<br/>mod_type / motif / annotation / results"] --> SI
  SI --> MCTX["computed mod_context"]
  SI --> SK["computed site_key<br/>(display label only)"]
```

### siteCoverage vs deprecated coverage

Use `siteCoverage(object)` to retrieve the coverage assay in new code.
`coverage(commaData)` is a deprecated compatibility method: `coverage()` is an
established IRanges/GenomicRanges generic for computing genomic (Rle) coverage,
so overloading it for assay retrieval is confusing. The compatibility method
emits a deprecation notice and delegates to `siteCoverage()`. It also rejects
IRanges-style arguments (`shift`, `width`, `weight`, and any `...`) with an
error, because those are meaningless for assay retrieval.

### filterSites() and bracket subsetting

`filterSites()` is the preferred high-level filter. It accepts optional
`mod_type`, `condition`, `chrom`, `motif`, and `mod_context` arguments; unset
arguments are ignored. Filters are combined (ANDed) and delegate to the
internal `.planSiteFilters()` planner, which resolves matching site rows and
sample columns and then applies `[`. Sites with `NA` motif are excluded when a
`motif` filter is active. When filtering by `condition`, `sampleInfo()` must
contain a `condition` column.

```r
six_ma <- filterSites(comma_example_data, mod_type = "6mA")
gatc   <- filterSites(comma_example_data, motif = "GATC")
gatc2  <- filterSites(comma_example_data, mod_context = "6mA_GATC")
```

For arbitrary index-based selection, use `[`. Rows are sites, columns are
samples:

```r
sub <- comma_example_data[1:50, ]      # first 50 sites, all samples
```

The `[` method tags rows with a temporary internal index, delegates to the
`SummarizedExperiment` `[` method, re-wraps the result as `commaData`, and
subsets stored `diffMethyl` result layers to the retained rows so every slot
stays consistent.

### Deprecated subset.commaData

`subset.commaData()` (and the S4 `subset` method that forwards to it) is
deprecated to avoid masking `base::subset()`. It warns and forwards to
`filterSites()`. Prefer `filterSites()` for common filters or `[` for
index-based subsetting.

## Integration points

- Accessors read the same slots populated by the constructor and parsers; see
  [loadAnnotation and the constructor](data-import/index.md).
- `annotation()` and `motifSites()` expose the `GRanges` that
  [annotation](features--annotation) consumes and produces.
- `siteInfo()` surfaces the annotation and `diffMethyl()` result columns added
  to `rowData`, and its `mod_context` grouping drives per-context differential
  analysis.
- `resultLayers()` reflects runs written by `diffMethyl()`.

## Entry points for modification

- Add or change an accessor: edit `R/accessors.R`, keeping the generic +
  `commaData` method pair and the roxygen `@param`/`@return`/`@examples` block,
  then run `Rscript -e "devtools::document()"`.
- Extend filtering criteria: update `.planSiteFilters()` and `filterSites()`
  together in `R/accessors.R`, and mirror validation via
  `.validateSiteFilterValues()`.
- Adjust the assay/result layer registries: edit `R/assay_layers.R` or
  `R/result_layers.R`.

## Key source files

| Path | Contents |
|---|---|
| `R/accessors.R` | All core accessors, `siteInfo()`, `filterSites()`, `[`, deprecated `coverage()`/`subset.commaData()`, `.computeModContext()`, `.planSiteFilters()` |
| `R/assay_layers.R` | `assayLayers()` and layer default resolution |
| `R/result_layers.R` | `resultLayers()` registry of named result runs |
