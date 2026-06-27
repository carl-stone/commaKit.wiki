# commaData

Active contributors: Carl Stone

## Purpose

`commaData` is the central S4 class of commaKit. Every analysis, parser, and plotting function accepts it and, where it makes sense, returns it. It extends `RangedSummarizedExperiment` (`R/commaData_class.R`) so that genomic positions live in `rowRanges()` as 1-bp `GRanges`, enabling native `findOverlaps()`-based operations for annotation and merging. Rows are methylation sites; columns are samples.

## What lives where

| Location | Holds |
|---|---|
| `rowRanges()` | One 1-bp `GRanges` per site, carrying genome sizes through its `Seqinfo`. |
| `mcols(rowRanges())` | Per-site metadata: `mod_type` (factor with levels `6mA`, `5mC`, `4mC`) and `motif` (character sequence context such as `GATC` or `CCWGG`, or `NA` for Dorado/Megalodon). |
| `assays` | `methylation` (beta values 0-1, `NA` below `min_coverage`), `coverage` (read depth), and the count assays `mod_counts`, `canonical_counts`, `other_mod_counts` when the caller provides them. |
| `colData()` | Per-sample metadata: `sample_name` and `replicate` are required; `condition` is optional. |
| `metadata()` | `caller`, `min_coverage`, `annotation`, `motifSites`, plus the assay-layer and result-layer registries. |
| `Seqinfo` | Chromosome sizes and circularity, attached to `rowRanges()`, read with `seqlengths()`/`seqinfo()`. |

The `mod_context` is not stored. It is computed on demand from `mod_type` and `motif` (for example `6mA_GATC`), falling back to `mod_type` alone when motif is `NA`. See [Sites and mod_context](primitives--sites-and-mod-context).

## Object layout

```mermaid
graph TD
    subgraph commaData [commaData extends RangedSummarizedExperiment]
        RR["rowRanges(), 1-bp GRanges, one per site"]
        MC["mcols(rowRanges), mod_type (factor), motif (chr or NA)"]
        SI["Seqinfo, genome sizes, circular flags"]
        A["assays, methylation, coverage,<br/>mod_counts, canonical_counts, other_mod_counts"]
        CD["colData(), sample_name, replicate, condition"]
        MD["metadata(), caller, min_coverage, annotation,<br/>motifSites, assay registry, result registry"]
    end
    RR --> MC
    RR --> SI
```

## Accessors

The accessor functions are defined in `R/accessors.R` (data and metadata accessors), `R/assay_layers.R` (`assayLayers`), and `R/result_layers.R` (`resultLayers`).

| Accessor | Returns | Source |
|---|---|---|
| `methylation()` | Beta-value matrix (sites x samples), `NA` below `min_coverage` | `R/accessors.R` |
| `siteCoverage()` | Read-depth matrix | `R/accessors.R` |
| `modCounts()` | Target-modification read counts | `R/accessors.R` |
| `canonicalCounts()` | Canonical/unmodified read counts | `R/accessors.R` |
| `otherModCounts()` | Non-target modified read counts | `R/accessors.R` |
| `sampleInfo()` | `colData` as a `data.frame` | `R/accessors.R` |
| `siteInfo()` | Flat `DataFrame` of coordinates plus mcols, with computed `mod_context` and `site_key` | `R/accessors.R` |
| `modTypes()` | Sorted unique modification types | `R/accessors.R` |
| `modContexts()` | Sorted unique computed `mod_context` strings | `R/accessors.R` |
| `motifs()` | Sorted unique non-`NA` motif strings | `R/accessors.R` |
| `genomeSizes()` | Named chromosome-size vector from `Seqinfo`, or `NULL` | `R/accessors.R` |
| `annotation()` | Genomic feature `GRanges` from `metadata()`, possibly empty | `R/accessors.R` |
| `motifSites()` | Motif-instance `GRanges` from `metadata()`, possibly empty | `R/accessors.R` |
| `caller()` | Caller name, or `NA` | `R/accessors.R` |
| `minCoverage()` | Minimum coverage threshold, or `NA` | `R/accessors.R` |
| `assayLayers()` | Tabular assay registry (names, roles, types, provenance, parents, defaults) | `R/assay_layers.R` |
| `assayProvenance()` | Raw assay provenance list from `metadata()` | `R/accessors.R` |
| `resultLayers()` | Tabular registry of differential methylation runs | `R/result_layers.R` |
| `filterSites()` | A subset `commaData` filtered by `mod_type`, `motif`, `mod_context`, `chrom`, or `condition` | `R/accessors.R` |

## How it works

### Validity invariants

`setValidity("commaData", ...)` in `R/commaData_class.R` enforces the contract that all functions rely on:

- `rowRanges()` mcols must contain `mod_type` and `motif`.
- All `rowRanges()` must be 1-bp ranges, one per site.
- `mod_type` must be a factor whose levels and values are within `6mA`, `5mC`, `4mC`.
- `motif` must be a character vector (`NA` allowed).
- `colData()` must contain `sample_name` and `replicate`.
- The `methylation` and `coverage` assays must be present.
- `methylation` values must be beta values in `[0, 1]` or `NA`.
- `coverage` and the count assays must be non-negative, integer-like, or `NA`.
- Where present, `mod_counts + canonical_counts + other_mod_counts` must be `<= coverage`.

### show()

The `show()` method prints a compact summary: class, site and sample counts, modification types, motifs, computed mod contexts, conditions, genome size from `Seqinfo`, annotation and motif-site counts, caller, and `min_coverage`.

### Deprecated compatibility paths

`coverage(commaData)` is a deprecated wrapper that forwards to `siteCoverage()`; it exists because `IRanges::coverage()` has a different Bioconductor meaning (genomic/Rle coverage), and it rejects IRanges-style arguments. `subset.commaData()` is deprecated in favor of `filterSites()`. New code should use `siteCoverage()` and `filterSites()`.

## Integration points

- Parsers (`R/parse_modkit.R`, `R/parse_dorado.R`, `R/parse_megalodon.R`) feed the shared constructor that builds `commaData`.
- `diffMethyl()` writes result layers into `metadata()` and mirrors the active run into `dm_*` row data columns. See [Result layers](primitives--result-layers).
- Derived assay matrices are registered through the assay-layer registry. See [Assay layers](primitives--assay-layers).
- Bracket subsetting (`[`) re-wraps the `SummarizedExperiment` result and subsets stored result layers in step with the rows.

## Entry points for modification

- Add or change a slot-level invariant: update `setValidity()` in `R/commaData_class.R`, the affected accessor in `R/accessors.R`, and tests together.
- Add an accessor: define a generic and method in `R/accessors.R`, following the existing `setGeneric`/`setMethod` pattern.
- Change the printed summary: edit the `show()` method in `R/commaData_class.R`.

## Key source files

| File | Role |
|---|---|
| `R/commaData_class.R` | Class definition, validity rules, `show()` |
| `R/accessors.R` | Data and metadata accessors, `filterSites()`, `.computeModContext()` |
| `R/commaData_constructor.R` | Constructor that assembles the object |
| `R/assay_layers.R` | `assayLayers()` registry view |
| `R/result_layers.R` | `resultLayers()` registry view |

## Related pages

- [Architecture](overview--architecture)
- [Data models](reference--data-models)
- [Data import](features--data-import)
- [Design decisions](background--design-decisions)
