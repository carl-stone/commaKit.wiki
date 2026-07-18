# Primitives

Active contributors: carl-stone

## Purpose

This lens documents the foundational domain objects that every commaKit workflow is built on. These primitives define the shared data contract: the central `commaData` object, the named additive assay layers it stores, and the named differential-methylation result layers attached to it. Understanding these objects is a prerequisite for reading any feature-level documentation, because parsers, analyses, accessors, and plots all accept and return a `commaData` object.

## Directory layout

The primitives are implemented in a small set of R source files under `R/`:

| File | Responsibility |
|---|---|
| `R/commaData_class.R` | S4 class definition, validity rules, `show()` method |
| `R/commaData_constructor.R` | Builds a valid `commaData` from parsed caller output |
| `R/accessors.R` | Accessors and derived views (`siteInfo`, `methylation`, `siteCoverage`, `modContexts`, etc.) |
| `R/assay_layers.R` | Named additive assay-layer registry and provenance |
| `R/result_layers.R` | Named differential-methylation result-layer registry and the `dm_*` mirror |

## Key abstractions

| Abstraction | Where defined | Summary |
|---|---|---|
| `commaData` S4 class | `R/commaData_class.R` | Extends `RangedSummarizedExperiment`; rows are 1-bp methylation sites, columns are samples |
| Assay layers | `R/assay_layers.R` | Named matrices (`methylation`, `coverage`, counts, plus derived layers) with per-layer provenance |
| Result layers | `R/result_layers.R` | Named `diffMethyl` result runs stored in metadata, with the active run mirrored to `dm_*` columns |

## Sub-pages

- [commaData](primitives--commadata): the S4 class, its slots, validity rules, and derived fields.
- [Assay layers](primitives--assay-layers): the additive named-assay registry and provenance.
- [Result layers](primitives--result-layers): named differential-methylation results and the compatibility mirror.

## How it works

```mermaid
graph TD
  A[commaData object] --> B[rowRanges: 1-bp GRanges sites]
  A --> C[colData: samples]
  A --> D[assays: named matrices]
  A --> E[metadata]
  D --> F[Assay layers registry]
  E --> F
  E --> G[Result layers registry]
  G --> H[dm_* mirror in rowData]
```

## Integration points

- [System architecture and data flow](overview--architecture) shows where these primitives sit in the overall pipeline.
- [Parsing caller output and constructing commaData](features--data-import) covers how the constructor populates these objects.
- [diffMethyl testing and result layers](features--differential-methylation) covers how result layers are produced.
- [Accessors and filterSites](features--accessors-and-filtering) covers retrieval and subsetting.
- [Assay and metadata field reference](reference--data-models) is the field-level reference.

## Entry points for modification

- To change the data contract (required assays, required columns, value invariants), start in `R/commaData_class.R`.
- To change how objects are assembled from caller output, start in `R/commaData_constructor.R`.
- To add a derived assay or a new result run type, start in `R/assay_layers.R` or `R/result_layers.R` respectively.

## Key source files

| File | Role |
|---|---|
| `R/commaData_class.R` | Class, validity, `show()` |
| `R/commaData_constructor.R` | Constructor |
| `R/accessors.R` | Accessors and derived views |
| `R/assay_layers.R` | Assay-layer registry |
| `R/result_layers.R` | Result-layer registry |
