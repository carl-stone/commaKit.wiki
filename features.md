# Features

commaKit provides user-visible workflows for genome-wide bacterial DNA methylation analysis. This section covers the end-to-end analysis pipeline and the feature set available to users.

## Feature overview

| Feature | Function(s) | Description |
|---|---|---|
| Data import | `commaData()` | Construct from modkit, Dorado, or Megalodon output |
| Quality control | `methylomeSummary()`, `coverageDepth()`, `varianceByDepth()` | Per-sample summary statistics and diagnostics |
| Visualization | `plot_coverage()`, `plot_methylation_distribution()`, `plot_pca()` | QC plots for coverage, beta distributions, PCA |
| Site annotation | `annotateSites()` | Map sites to genomic features with three modes |
| Differential methylation | `diffMethyl()`, `results()`, `filterResults()` | Three backends, DESeq2-style interface |
| DM visualization | `plot_volcano()`, `plot_heatmap()` | Volcano plots and heatmaps of DM sites |
| Enrichment | `enrichMethylation()`, `buildKEGGTermGene()`, `buildKEGGGeneIDMap()` | GO/KEGG ORA and GSEA |
| Regional analysis | `slidingWindow()`, `summarizeRegions()` | Windowed and region-level summaries |
| Genome tracks | `plot_genome_track()`, `plot_metagene()`, `plot_tss_profile()` | Genome browser-style and profile plots |
| M-values | `mValues()` | Beta-to-M-value conversion for distance-based analyses |
| Export | `writeBED()` | Export sites to BED format |
| Motif search | `findMotifSites()` | Find motif instances in a genome |
| Multi-modification | `filterSites()`, `modTypes()`, `modContexts()` | 6mA, 5mC, 4mC in one object |

## Pages in this section

- [Analysis workflow](features--analysis-workflow) -- end-to-end walkthrough from import through export

## See also

- [Getting started](overview--getting-started) -- installation and quick start
- [Systems](systems) -- internal subsystem documentation
- [Glossary](overview--glossary) -- domain vocabulary
