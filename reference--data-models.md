# Data models

The `commaData` S4 class is the central data container for commaKit. It extends `RangedSummarizedExperiment` and stores genomic sites, assay matrices, sample metadata, genome info, annotations, and analysis results in a single object.

## Class definition

```r
setClass(
  "commaData",
  contains = "RangedSummarizedExperiment"
)
```

`commaData` adds no new slots. All data is stored through the inherited `RangedSummarizedExperiment` structure: `rowRanges` for genomic sites, `assays` for quantitative data, `colData` for sample metadata, and `metadata` for auxiliary information.

## rowRanges (genomic sites)

Genomic positions are stored in `rowRanges(object)` as 1-bp `GRanges`, one range per methylation site.

| Component | Storage | Contents |
|---|---|---|
| Coordinates | `rowRanges(object)` | 1-bp `GRanges` (width must be 1) |
| Site metadata | `mcols(rowRanges(object))` | `mod_type`, `motif`, `dm_*` result columns |

### Required mcols

| Field | Type | Meaning |
|---|---|---|
| `mod_type` | factor (levels: `4mC`, `5mC`, `6mA`) | Chemical modification type |
| `motif` | character (NA allowed) | Sequence context, e.g., `GATC` or `CCWGG` |

### Computed accessors

| Accessor | Returns |
|---|---|
| `modContexts(object)` | Unique `mod_context` values: `paste(mod_type, motif, sep = "_")`, or just `mod_type` if motif is NA |
| `siteInfo(object)` | Flat `DataFrame` with `chrom`, `position`, `strand`, mcols, computed `mod_context`, and computed `site_key` |
| `modTypes(object)` | Unique `mod_type` values present |
| `motifs(object)` | Unique `motif` values present |

`site_key` is a human-readable display label with format `chrom:position:strand:mod_type:motif`. It is not an alignment key.

## colData (sample metadata)

| Field | Type | Required | Meaning |
|---|---|---|---|
| `sample_name` | character | Yes | Sample identifier |
| `replicate` | integer | Yes | Replicate number |
| `condition` | character | Optional | Grouping variable for differential analysis |

`condition` is optional container metadata, but functions that need a grouping or design variable (such as `diffMethyl()`) validate that requirement locally.

## Assays

### Core required assays

| Assay | Accessor | Type | Meaning |
|---|---|---|---|
| `methylation` | `methylation(object)` | numeric [0, 1] or NA | Beta values; sites below `min_coverage` are NA |
| `coverage` | `siteCoverage(object)` | non-negative integer-like | Read depth at each site |

### Optional count-aware assays

| Assay | Accessor | Type | Meaning |
|---|---|---|---|
| `mod_counts` | `modCounts(object)` | non-negative integer-like | Reads called as target modification |
| `canonical_counts` | `canonicalCounts(object)` | non-negative integer-like | Reads called canonical or unmodified |
| `other_mod_counts` | `otherModCounts(object)` | non-negative integer-like | Reads called as non-target modifications |

For modkit pileup, `coverage` is the valid denominator: `mod_counts + canonical_counts + other_mod_counts`.

`coverage(object)` is deprecated. Use `siteCoverage(object)` in all new code.

### Assay layer metadata

| Metadata key | Contents |
|---|---|
| `metadata(object)$assay_provenance` | Per-layer type, source, parent assays, method, timestamp |
| `metadata(object)$assay_defaults` | Default role mapping for assay names |

Use `assayLayers(object)` and `assayProvenance(object)` for public access.

## Result layers

Differential methylation results are stored as named result layers.

| Metadata key | Contents |
|---|---|
| `metadata(object)$diffMethyl_results` | Named result layers with per-site statistics |
| `metadata(object)$diffMethyl_result_layers` | Provenance for each result layer |
| `metadata(object)$diffMethyl_default_result` | Name of the active or default result |

The active result is mirrored into bare `dm_*` columns in `rowData` for backward compatibility. Use `resultLayers(object)` to inspect named runs.

### Result columns (in rowData)

| Column | Meaning |
|---|---|
| `dm_delta_beta` | Effect size on beta scale (0-1) |
| `dm_pvalue` | Raw p-value |
| `dm_padj` | Adjusted p-value (genome-wide correction) |
| `dm_stat` | Test statistic (backend-specific) |

## Other metadata

| Metadata key | Accessor | Contents |
|---|---|---|
| `metadata(object)$annotation` | `annotation(object)` | `GRanges` of genomic features |
| `metadata(object)$motif_sites` | `motifSites(object)` | `GRanges` of motif instances |
| `metadata(object)$caller` | `caller(object)` | "modkit", "dorado", or "megalodon" |
| `metadata(object)$min_coverage` | `minCoverage(object)` | Integer coverage threshold |

Genome size information is stored in the `Seqinfo` attached to `rowRanges(object)`, accessible via `seqinfo(object)` or `seqlengths(object)`. Use `genomeSizes(object)` for chromosome sizes.

## Validity rules

The `setValidity("commaData", ...)` method enforces these constraints:

1. **rowRanges mcols must include `mod_type` and `motif`.**
2. **rowRanges must contain 1-bp ranges** (one per site). Any range with width != 1 is an error.
3. **`mod_type` must be a factor** with valid levels (`4mC`, `5mC`, `6mA`).
4. **`motif` must be a character vector** (NA allowed).
5. **colData must include `sample_name` and `replicate`.**
6. **Assays `methylation` and `coverage` must be present.**
7. **`methylation` values must be in [0, 1] or NA.**
8. **`coverage` values must be non-negative integer-like or NA.**
9. **`mod_counts`, `canonical_counts`, `other_mod_counts` must be non-negative integer-like or NA.**
10. **If count assays are present, `mod_counts + canonical_counts + other_mod_counts` must be <= `coverage`.**

## Key source files

| File | Purpose |
|---|---|
| `R/commaData_class.R` | Class definition and validity rules |
| `R/commaData_constructor.R` | Constructor and sample merging |
| `R/accessors.R` | All accessor functions |
| `R/assay_layers.R` | Assay layer registry and provenance |
| `R/result_layers.R` | Result layer registry and provenance |

## See also

- [commaData container](systems--comma-data) -- S4 class, constructor, and accessors
- [Architecture](overview--architecture) -- system design overview
- [Design decisions](background--design-decisions) -- rationale for data model choices
