# Reference

Active contributors: Carl Stone

## Purpose

This section is the lookup-oriented reference for commaKit. It documents the constructor arguments and package options, the full structure of the `commaData` object, and the package dependencies. Use it when you need exact argument names, defaults, metadata keys, or the role of a given dependency rather than a narrative walkthrough.

## Pages

| Page | Covers |
|---|---|
| [Configuration](reference--configuration) | `commaData()` constructor arguments and the error-tracking / logging package options and environment variables. |
| [Data models](reference--data-models) | The complete layout of the `commaData` object: assays, per-site mcols, colData, validity invariants, metadata keys, and `dm_*` result columns. |
| [Dependencies](reference--dependencies) | `Imports` and `Suggests` from `DESCRIPTION`, the code path each enables, biocViews, and the supported R / Bioconductor versions. |

## Exported symbols

The package exports 49 symbols (`NAMESPACE`): one class, the constructor, accessors and registries, analysis and export functions, and plotting functions.

### Core class and accessors

`commaData` (class and constructor), `methylation`, `siteCoverage`, `coverage` (deprecated method), `modCounts`, `canonicalCounts`, `otherModCounts`, `modContexts`, `modTypes`, `motifs`, `motifSites`, `genomeSizes`, `genome` (method), `annotation` (method), `caller`, `minCoverage`, `sampleInfo`, `siteInfo`, `assayLayers`, `assayProvenance`, `resultLayers`, `filterSites`, `subset` (deprecated method), `[` (method).

### Analysis, enrichment, and export

`diffMethyl`, `results`, `filterResults`, `annotateSites`, `loadAnnotation`, `findMotifSites`, `enrichMethylation`, `buildKEGGGeneIDMap`, `buildKEGGTermGene`, `coverageDepth`, `varianceByDepth`, `methylomeSummary`, `mValues`, `slidingWindow`, `summarizeRegions`, `writeBED`.

### Plots

`plot_coverage`, `plot_genome_track`, `plot_heatmap`, `plot_metagene`, `plot_methylation_distribution`, `plot_pca`, `plot_tss_profile`, `plot_volcano`.

## Related pages

- [commaData](primitives--commadata)
- [Architecture](overview--architecture)
- [Primitives](primitives)
