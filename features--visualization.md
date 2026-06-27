# Visualization

Active contributors: Carl Stone

## Purpose

commaKit ships eight plotting functions that turn a [commaData](primitives--commadata) object or a differential methylation results data frame into publication-style figures. Every function returns a `ggplot` object, so callers can add layers, themes, or save with `ggplot2::ggsave()`. The plots cover quality control (coverage, beta distribution, PCA), spatial views (genome track, metagene, TSS profile), and differential methylation summaries (volcano, heatmap).

## Key functions

| Function | File | What it shows |
|---|---|---|
| `plot_coverage()` | `R/plot_coverage.R` | Histogram of per-site sequencing depth per sample, log10 x-axis, with median coverage lines. |
| `plot_methylation_distribution()` | `R/plot_distribution.R` | Density of methylation beta values (0-1) per sample, faceted by `mod_type` when multiple types are present. |
| `plot_pca()` | `R/plot_pca.R` | PC1 vs PC2 of per-sample methylation profiles for sample-level QC and outlier detection. |
| `plot_genome_track()` | `R/plot_genome_track.R` | Genome browser-style per-site beta along a chromosome region, faceted by sample, with an optional feature annotation track. |
| `plot_metagene()` | `R/plot_metagene.R` | Mean beta across normalized feature positions (TSS to TTS) per sample. |
| `plot_tss_profile()` | `R/plot_tss_profile.R` | Individual sites at signed base-pair distance from the nearest TSS, optional loess smooth. |
| `plot_volcano()` | `R/plot_volcano.R` | Effect size (`dm_delta_beta`) vs significance (`-log10(dm_padj)`) for differential methylation results. |
| `plot_heatmap()` | `R/plot_heatmap.R` | Beta heatmap of the top differentially methylated sites across samples, with a sample annotation strip. |

## How it works

### Shared conventions

- All eight functions accept `mod_context = NULL` (along with `mod_type` and `motif`) and apply consistent site filtering through the internal `.applySiteFilters()` helper, so any plot can be scoped to a modification context such as `6mA_GATC`.
- Modification-type colours come from a single shared palette in `R/plot_helpers.R` (`.modTypePalette()` / `.MOD_TYPE_PALETTE`: `6mA` red, `5mC` blue, `4mC` green) with a grey fallback for unknown types. `plot_genome_track()` and `plot_tss_profile()` use it for `mod_type` colouring.
- `patchwork` is an optional dependency used to compose multi-panel figures. `plot_genome_track()` stacks the methylation and annotation tracks, and `plot_heatmap()` stacks the sample annotation strip above the heatmap; when `patchwork` is not installed both functions message and return the primary panel only.

### Variance-stabilized PCA

`plot_pca()` does not run PCA on raw beta values. It first converts beta to M-values via `mValues()` (with `alpha = 0.5`), which are variance-stabilized and more reliable for distance-based analyses when many sites sit near 0 or 1. Sites with any `NA` M-value across samples are dropped to form a complete matrix, then `stats::prcomp()` is run with centering and without scaling. Passing `return_data = TRUE` returns the per-sample scores data frame (with `PC1`, `PC2`, `sample_name`, and `sampleInfo` columns) and a `percentVar` attribute, so callers can build custom plots.

### Spatial profiles

`plot_metagene()` calls `annotateSites(keep = "metagene")` to assign each overlapping site a normalized position (0 = TSS, 1 = TTS) and averages beta within `n_bins`. `plot_tss_profile()` narrows features to 1-bp TSS points and calls `annotateSites(keep = "proximity", window = ...)` to get signed base-pair distances, then plots each individual site. It supports `color_by` (`sample`, `regulatory_element`, `mod_type`, `mod_context`, or `none`) and `facet_by` (`none`, `sample`, `mod_type`, or `mod_context`), and can overlay a per-group loess smooth.

### Differential methylation views

`plot_volcano()` works directly on a `results()` data frame, colours sites as hypermethylated, hypomethylated, or not significant, clamps `dm_padj` at `.Machine$double.xmin` to keep `-log10` finite, and facets by `mod_context` when multiple contexts are present. `plot_heatmap()` maps the top sites (ranked by `dm_padj`) back to the `commaData` object using the integer row-index row names that `results()` preserves, orders rows by `dm_delta_beta`, and renders a blue-white-red beta gradient.

```mermaid
flowchart LR
  CD[commaData] --> QC[QC: plot_coverage, plot_methylation_distribution, plot_pca]
  CD --> SP[Spatial: plot_genome_track, plot_metagene, plot_tss_profile]
  DM[results from diffMethyl] --> V[plot_volcano]
  DM --> H[plot_heatmap]
  CD --> H
  SP -->|annotateSites| ANN[metagene / proximity positions]
  QC --> G[ggplot object]
  SP --> G
  V --> G
  H --> G
```

## Integration points

- QC plots depend only on assays in [commaData](primitives--commadata) and degrade gracefully when `condition` is absent (QC-only objects still plot).
- `plot_volcano()` and `plot_heatmap()` consume the output of [Differential methylation](features--differential-methylation) via `results()`; `plot_heatmap()` relies on the row-index row-name contract preserved by `results()`.
- `plot_genome_track()`, `plot_metagene()`, and `plot_tss_profile()` use feature annotation from [Site annotation](features--site-annotation).
- `plot_coverage()` and `plot_pca()` complement the [Quality control](features--quality-control) diagnostics.
- Chromosome bounds in `plot_genome_track()` come from `genomeSizes()` / `Seqinfo`; see [Design decisions](background--design-decisions) (D-009 seqinfo genome size).

## Entry points for modification

- Change modification-type colours in `R/plot_helpers.R` (`.MOD_TYPE_PALETTE`).
- Adjust shared site filtering behavior in `.applySiteFilters()` (used by every plot).
- Add new `color_by`/`facet_by` options or smoothing behavior in `R/plot_tss_profile.R`.
- Change the volcano significance categories or the heatmap colour scale in `R/plot_volcano.R` and `R/plot_heatmap.R`.
- Multi-panel composition is centralized on `patchwork::wrap_plots()` in `R/plot_genome_track.R` and `R/plot_heatmap.R`.

## Key source files

| File | Role |
|---|---|
| `R/plot_coverage.R` | Coverage depth histogram. |
| `R/plot_distribution.R` | Methylation beta density plot. |
| `R/plot_pca.R` | M-value PCA, with `return_data` support. |
| `R/plot_genome_track.R` | Genome browser-style track with optional annotation panel. |
| `R/plot_metagene.R` | Normalized metagene profile. |
| `R/plot_tss_profile.R` | Signed TSS-distance profile with optional smooth, plus colour-lighten/darken helpers. |
| `R/plot_volcano.R` | Differential methylation volcano plot. |
| `R/plot_heatmap.R` | Top differential sites heatmap with annotation strip. |
| `R/plot_helpers.R` | Shared modification-type colour palette. |
