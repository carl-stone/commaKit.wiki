# Data models

Field reference for the [`commaData`](primitives--commadata) object. The
class extends `RangedSummarizedExperiment`, so it inherits `assays()`,
`rowRanges()`, `colData()`, and `metadata()`. This page documents what
commaKit puts in each slot. See [commaData](primitives--commadata) for
the class definition and validity rules, and [Assay layers](primitives--assay-layers)
and [Result layers](primitives--result-layers) for the layer registries.

## Assays (site x sample matrices)

| Assay | Type | Required | Description |
|---|---|---|---|
| `methylation` | numeric | Yes | Beta values (proportion modified, 0-1). `NA` below `min_coverage`. |
| `coverage` | integer | Yes | Read depth at each site. |
| `mod_counts` | integer | No | Reads called as the target modification. |
| `canonical_counts` | integer | No | Reads called canonical/unmodified. |
| `other_mod_counts` | integer | No | Reads called as non-target modifications. For modkit, `coverage = mod_counts + canonical_counts + other_mod_counts`. |

Raw assays are immutable. Derived layers are added under unique names via
`.addAssayLayer()` with provenance. See
[Assay layers](primitives--assay-layers).

## rowRanges (1-bp GRanges, one per site)

Genomic positions are stored as 1-bp `GRanges` in `rowRanges()`. The class
validity check rejects ranges with width != 1.

| mcols field | Type | Required | Description |
|---|---|---|---|
| `mod_type` | factor | Yes | Chemical modification. Levels `c("4mC", "5mC", "6mA")`. |
| `motif` | character | No | Sequence context (e.g. `GATC`, `CCWGG`). `NA` for Dorado/Megalodon. |
| `mod_context` | - | Derived | Not stored. Computed as `paste(mod_type, motif, sep = "_")`, falling back to `mod_type`. Use `modContexts()`. |

`siteInfo()` returns a flat `DataFrame` combining chrom, position, strand
from the `GRanges` with the mcols columns. `site_key` is a computed display
label (`chrom:position:strand:mod_type:motif`), not an alignment key.

## colData (per-sample metadata)

| Field | Type | Required | Description |
|---|---|---|---|
| `sample_name` | character | Yes | Sample identifier. |
| `replicate` | - | Yes | Replicate indicator. |
| `condition` | - | No | Grouping variable for `diffMethyl()`. Functions that need it validate its presence locally. |

## metadata (package-level)

| Key | Type | Description |
|---|---|---|
| `caller` | character | Methylation caller: `"modkit"`, `"dorado"`, or `"megalodon"`. Read with `caller()`. |
| `min_coverage` | integer | Coverage threshold. Read with `minCoverage()`. |
| `annotation` | GRanges | Genomic annotation features. Read with `annotation()`. |
| `motif_sites` | GRanges | Motif site positions. Read with `motifSites()`. |
| `assay_provenance` | list | Assay layer registry. Read with `assayLayers()` / `assayProvenance()`. |
| `assay_defaults` | list | Default role-to-assay mapping. |
| `diffMethyl_results` | list | Named result layers from `diffMethyl()`. |
| `diffMethyl_result_layers` | list | Result layer provenance. Read with `resultLayers()`. |
| `diffMethyl_default_result` | character | Active/default result layer name. |

Genome sizes come from the `Seqinfo` attached to `rowRanges()`, accessible via
`seqlengths(object)` or `genomeSizes(object)`. Never hardcode organism values
(D-009).

## Result layer columns (rowData dm_* mirror)

When a `diffMethyl()` result layer is active, these bare columns are mirrored
into `rowData()`:

| Column | Description |
|---|---|
| `dm_delta_beta` | Effect size on the beta scale (treatment - reference). |
| `dm_pvalue` | Raw p-value from the backend. |
| `dm_padj` | commaKit adjusted p-value (genome-wide, D-015). |
| `dm_methylkit_qvalue` | methylKit q-value (methylKit backend only). |
| `dm_stat` / `dm_logFC` | Backend-specific statistics, when available. |

See [Result layers](primitives--result-layers) and
[Differential methylation](features--differential-methylation).

## Related

- [commaData](primitives--commadata)
- [Assay layers](primitives--assay-layers)
- [Result layers](primitives--result-layers)
- [Dependencies](reference--dependencies)
