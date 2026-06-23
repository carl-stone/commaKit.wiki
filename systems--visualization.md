# Visualization

commaKit provides eight plot functions that return `ggplot` objects, giving users full control to customize, combine, or theme the output. All plots share a common site-filtering pattern (`mod_type`, `motif`, `mod_context`) and a shared mod_type color palette. Two functions (`plot_genome_track`, `plot_heatmap`) use `patchwork` to compose multi-panel layouts when the package is available.

## Purpose

The visualization layer turns a `commaData` object into publication-ready diagnostic and result figures. It covers QC (coverage and beta distributions, PCA), genomic context (genome tracks, metagene, TSS profiles), and differential methylation results (volcano, heatmap). Because every function returns a bare `ggplot` object rather than drawing to a device, callers can add geoms, change themes, or compose panels with `patchwork` without modifying package code.

## Key abstractions

| Abstraction | Description |
|---|---|
| `plot_coverage()` | Histogram of sequencing depth per sample, log10 x-axis, optional per-sample faceting or overlay. |
| `plot_methylation_distribution()` | Density plot of beta values (0 to 1), optionally faceted by `mod_type` and colored per sample. |
| `plot_pca()` | PCA of methylation profiles using M-values internally, PC1 vs PC2 with variance-explained labels. Can return the scores data.frame via `return_data = TRUE`. |
| `plot_genome_track()` | Genome browser-style scatter of beta values along a chromosome region, one panel per sample, with an optional annotation track of feature rectangles composed via `patchwork`. |
| `plot_metagene()` | Average beta across normalized feature positions (0 = TSS, 1 = TTS), one line per sample. Internally calls `annotateSites(keep = "metagene")`. |
| `plot_tss_profile()` | Individual site beta values at signed base-pair distance from the nearest TSS, with optional regulatory-element coloring and loess smoothing. Internally calls `annotateSites(keep = "proximity")`. |
| `plot_volcano()` | Volcano plot from `results()`, coloring sites as hypermethylated, hypomethylated, or not significant, optionally faceted by `mod_context`. |
| `plot_heatmap()` | Heatmap of top differentially methylated sites across samples, ordered by delta beta, with an optional sample annotation strip composed via `patchwork`. |
| `.MOD_TYPE_PALETTE` | Shared named character vector mapping `6mA` to red, `5mC` to blue, `4mC` to green. Unknown types fall back to `grey50` with a warning. |
| `.modTypePalette()` | Internal helper returning the palette (plus fallbacks) for the `mod_type` values present in the data. |

## How it works

### Common patterns

Every plot function validates that `object` is a `commaData` instance, then calls the internal `.applySiteFilters()` helper to subset sites by `mod_type`, `motif`, and `mod_context`. This keeps the filtering contract consistent with the rest of the package (see [comma-data.md](systems--comma-data)). Sites with `NA` beta or coverage values are silently dropped from the plot data. Where relevant, the optional `condition` column from `sampleInfo(object)` is joined into the plotting data so QC plots work even for import-only objects lacking condition metadata.

All eight functions return a `ggplot` object. They use `ggplot2::theme_bw()` (or `theme_minimal()` for the heatmap) as the base theme. The mod_type color palette is defined once in `R/plot_helpers.R` and consumed by `plot_genome_track`, `plot_tss_profile`, and `plot_volcano` (via significance categories).

### PCA uses M-values

`plot_pca()` converts beta values to M-values via `mValues(alpha = 0.5)` before computing PCA. M-values are variance-stabilized relative to beta values, making distance-based analyses more reliable when many sites are near 0 or 1. Sites with any `NA` M-values across samples are removed to produce a complete data matrix, and PCA is computed via `stats::prcomp` with centering but no scaling. When `return_data = TRUE`, the function returns the scores data.frame (with an `attr(result, "percentVar")` attribute) instead of a ggplot, enabling custom plots.

### Metagene vs TSS profile

`plot_metagene()` and `plot_tss_profile()` both contextualize methylation relative to gene starts but differ in approach. `plot_metagene()` normalizes positions to `[0, 1]` across each feature (0 = TSS, 1 = TTS), bins sites, and plots the mean beta per bin as a line. `plot_tss_profile()` shows every individual site at its exact signed base-pair distance from the nearest TSS (negative = upstream, positive = downstream), preserving absolute spacing of promoter elements. The latter supports coloring by regulatory feature overlap (sigma binding, promoter -10/-35, TF binding) and optional loess smoothing with per-group stability warnings.

### Patchwork composition

`plot_genome_track()` composes a methylation scatter (faceted per sample) with an annotation track of feature rectangles using `patchwork::wrap_plots(..., ncol = 1, heights = c(3, 1))` when `patchwork` is installed. If `patchwork` is unavailable, it returns the methylation plot alone with a message. `plot_heatmap()` similarly composes a sample annotation strip above the main heatmap via `patchwork::wrap_plots(..., ncol = 1, heights = c(n_annotation, 10))` when annotation columns are requested and `patchwork` is available.

### Volcano and heatmap from results

`plot_volcano()` and `plot_heatmap()` consume a `data.frame` from `results()` (see [differential-methylation.md](systems--differential-methylation)). `plot_volcano()` clamps zero adjusted p-values to `.Machine$double.xmin` before applying `-log10()` to keep coordinates finite, classifies sites into hypermethylated, hypomethylated, or not significant, and optionally facets by `mod_context`. `plot_heatmap()` maps result rows back to the `commaData` object through integer row names preserved by `results()`, selects the top `n_sites` by ascending `dm_padj`, orders them by `dm_delta_beta`, and renders a blue-white-red gradient tile plot.

## Integration points

- All plot functions consume `commaData` accessors (`methylation()`, `siteCoverage()`, `siteInfo()`, `sampleInfo()`, `genomeSizes()`, `annotation()`). See [comma-data.md](systems--comma-data).
- `plot_pca()` depends on `mValues()` for variance stabilization. See [qc-diagnostics.md](systems--qc-diagnostics).
- `plot_metagene()` and `plot_tss_profile()` internally call `annotateSites()` to compute normalized or proximity positions.
- `plot_volcano()` and `plot_heatmap()` consume `results()` output from `diffMethyl()`. See [differential-methylation.md](systems--differential-methylation).
- `plot_genome_track()` and `plot_heatmap()` use `patchwork` (Suggests) for multi-panel composition.
- The visualization layer fits into the end-to-end workflow documented in [analysis-workflow.md](features--analysis-workflow) and the system architecture in [architecture.md](overview--architecture).

## Entry points for modification

- To change the mod_type color palette, edit `.MOD_TYPE_PALETTE` in `R/plot_helpers.R`. Unknown mod_type values fall back to `grey50` via `.modTypePalette()`.
- To add a new plot function, follow the established pattern: validate `object`, call `.applySiteFilters()`, build a long data.frame, construct a `ggplot`, and return it. Add roxygen with `@return` documenting the ggplot.
- To change PCA transformation parameters, edit the `mValues()` call inside `plot_pca()` (currently `alpha = 0.5`).
- To change heatmap site ordering or selection, edit the `order()` and `seq_len(n_use)` logic in `plot_heatmap()`.
- To change patchwork layout proportions, edit the `heights` arguments in `plot_genome_track()` and `plot_heatmap()`.

## Key source files

| File | Role |
|---|---|
| `R/plot_coverage.R` | `plot_coverage()` coverage depth histogram. |
| `R/plot_distribution.R` | `plot_methylation_distribution()` beta density plot. |
| `R/plot_pca.R` | `plot_pca()` M-value PCA scatter. |
| `R/plot_genome_track.R` | `plot_genome_track()` genome browser-style track with annotation. |
| `R/plot_metagene.R` | `plot_metagene()` normalized feature profile. |
| `R/plot_tss_profile.R` | `plot_tss_profile()` signed TSS distance scatter with regulatory coloring and loess. |
| `R/plot_volcano.R` | `plot_volcano()` DM volcano plot. |
| `R/plot_heatmap.R` | `plot_heatmap()` top DM site heatmap with annotation strip. |
| `R/plot_helpers.R` | Shared `.MOD_TYPE_PALETTE` constant and `.modTypePalette()` helper. |

## Contributors

- Carl
