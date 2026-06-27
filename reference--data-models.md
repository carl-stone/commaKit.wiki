# Data models

Active contributors: Carl Stone

## Purpose

This page is a structural reference for the `commaData` object: where each piece of data lives, the assay matrices and their constraints, the required per-site and per-sample columns, the validity invariants enforced by the class, the metadata keys, and the `dm_*` result columns written by differential methylation. Definitions are drawn from `R/commaData_class.R` and `R/commaData_constructor.R`. For a narrative view of the object, see [commaData](primitives--commadata).

## Where each piece lives

`commaData` extends `RangedSummarizedExperiment` (`R/commaData_class.R`). Rows are 1-bp methylation sites; columns are samples.

| Location | Holds |
|---|---|
| `rowRanges()` | One 1-bp `GRanges` per site, carrying genome sizes through its `Seqinfo`. |
| `mcols(rowRanges())` | Per-site metadata: `mod_type` and `motif`. |
| `assays` | `methylation`, `coverage`, and the count assays `mod_counts`, `canonical_counts`, `other_mod_counts`. |
| `colData()` | Per-sample metadata: `sample_name`, `replicate`, optional `condition`. |
| `metadata()` | `caller`, `min_coverage`, `annotation`, `motifSites`, the assay-layer registry, and the result-layer registry. |
| `Seqinfo` (on `rowRanges()`) | Chromosome sizes and circularity, read with `seqlengths()` / `seqinfo()`. |

## Assay matrices

Each assay is a sites x samples matrix. `methylation` and `coverage` are always present; the count assays carry `NA` when the caller does not report them (for example Megalodon).

| Assay | Type | Meaning |
|---|---|---|
| `methylation` | numeric (beta 0-1) | Proportion of reads called methylated. `NA` when coverage is below `min_coverage` or the site is absent in a sample. For modkit, `beta = mod_counts / coverage`. |
| `coverage` | integer | Read depth at each site. |
| `mod_counts` | integer | Reads called as the target modification, when reported by the caller. |
| `canonical_counts` | integer | Reads called canonical or unmodified, when reported. |
| `other_mod_counts` | integer | Reads called as non-target modifications, when reported. |

For modkit pileup, `coverage` is the valid denominator and the count assays satisfy `mod_counts + canonical_counts + other_mod_counts <= coverage`.

## Required per-site columns (mcols)

| Column | Type | Notes |
|---|---|---|
| `mod_type` | factor | Levels `6mA`, `5mC`, `4mC`. Enforces valid modification types at the data-structure level. |
| `motif` | character (`NA` allowed) | Sequence context such as `GATC` or `CCWGG`. `NA` for Dorado and Megalodon callers. |

The `mod_context` is not stored. It is computed on demand as `paste(mod_type, motif, sep = "_")` (for example `6mA_GATC`), falling back to `mod_type` alone when motif is `NA`. The `site_key` (for example `chr1:512:+:6mA:GATC`) is a computed display label, not a stored or alignment column.

## Required per-sample columns (colData)

| Column | Type | Notes |
|---|---|---|
| `sample_name` | character | Required. Also used as row names of `colData()`. |
| `replicate` | required | Required per-sample identifier. |
| `condition` | optional | Used by design-aware functions such as `diffMethyl()`; validated locally where needed. |

## Validity invariants

`setValidity("commaData", ...)` in `R/commaData_class.R` enforces:

| Invariant | Rule |
|---|---|
| Required mcols | `rowRanges()` mcols must include `mod_type` and `motif`. |
| 1-bp ranges | Every `rowRanges()` entry must have width 1. |
| mod_type factor | `mod_type` must be a factor whose levels and values are within `6mA`, `5mC`, `4mC`. |
| motif type | `motif` must be a character vector (`NA` allowed). |
| Required colData | `colData()` must include `sample_name` and `replicate`. |
| Required assays | `methylation` and `coverage` must be present. |
| Beta range | `methylation` values must be in `[0, 1]` or `NA`. |
| Count ranges | `coverage` and the count assays must be non-negative, integer-like, or `NA`. |
| Count sum | Where present, `mod_counts + canonical_counts + other_mod_counts <= coverage`. |

## Metadata keys

| Key | Holds |
|---|---|
| `caller` | Caller name (`modkit`, `megalodon`, `dorado`). |
| `min_coverage` | Minimum coverage threshold used at construction. |
| `annotation` | Genomic feature `GRanges` (possibly empty). |
| `motifSites` | Genome-wide motif-instance `GRanges` (possibly empty). |
| `assay_provenance` | Per-assay provenance records (type, source, role, parents, method, params, default role). |
| `assay_defaults` | Default assay name for each role (`methylation`, `coverage`, `mod_counts`, `canonical_counts`, `other_mod_counts`). |
| `diffMethyl_results` | Stored differential methylation result runs. |
| `diffMethyl_result_layers` | Provenance for each named result run. |
| `diffMethyl_default_result` | Name of the active run mirrored into row data. |

## Differential methylation result columns

The active result run is mirrored into `dm_*` row data columns.

| Column | Meaning |
|---|---|
| `dm_pvalue` | Per-site p-value. |
| `dm_padj` | Genome-wide adjusted p-value across all tested contexts. |
| `dm_delta_beta` | Effect size on the beta scale (0-1). |
| `dm_mean_beta_<condition>` | Mean beta per condition, one column per condition level. |

## Related pages

- [commaData](primitives--commadata)
- [Configuration](reference--configuration)
- [Dependencies](reference--dependencies)
- [Architecture](overview--architecture)
