# Visualization

Active contributors: carl-stone

## Purpose

commaKit ships eight `plot_*` functions that turn a
[`commaData`](primitives--commadata) object (or a
[`results()`](differential-methylation/index.md) data.frame) into publication-
ready figures for QC, spatial inspection, and differential methylation. Every
function returns a `ggplot` object built with `ggplot2` only, so plots can be
themed, saved, or further composed by the caller. No `ComplexHeatmap` or other
heavy plotting dependency is used; multi-panel figures use `patchwork` when it
is installed and degrade gracefully when it is not.

## Directory layout

Each plot lives in its own file under `R/`, with shared helpers in
`R/plot_helpers.R`:

- QC: `R/plot_coverage.R`, `R/plot_distribution.R`, `R/plot_pca.R`
- Spatial: `R/plot_genome_track.R`, `R/plot_metagene.R`, `R/plot_tss_profile.R`
- Differential: `R/plot_volcano.R`, `R/plot_heatmap.R`
- Shared: `R/plot_helpers.R`

## Key abstractions

| Function | Source | Primary input | Purpose |
|---|---|---|---|
| `plot_coverage()` | `R/plot_coverage.R` | `commaData` | Coverage-depth histogram per sample (log10 x-axis, median vline) |
| `plot_methylation_distribution()` | `R/plot_distribution.R` | `commaData` | Beta density per sample, faceted by `mod_type` |
| `plot_pca()` | `R/plot_pca.R` | `commaData` | PCA on M-values; color/shape by `sampleInfo` columns |
| `plot_genome_track()` | `R/plot_genome_track.R` | `commaData` | Browser-style beta vs position, optional annotation rectangles |
| `plot_metagene()` | `R/plot_metagene.R` | `commaData` + annotation | Mean beta across normalized gene bodies (TSS to TTS) |
| `plot_tss_profile()` | `R/plot_tss_profile.R` | `commaData` + annotation | Signed per-site distance from nearest TSS |
| `plot_volcano()` | `R/plot_volcano.R` | `results()` data.frame | Volcano of delta-beta vs `-log10(padj)` |
| `plot_heatmap()` | `R/plot_heatmap.R` | `results()` + `commaData` | `geom_tile` heatmap of top DM sites |

## How it works

### ggplot-only design

All eight functions construct and return a `ggplot` object; they never draw to
a device directly. Functions that compose more than one panel
(`plot_genome_track()` with an annotation track, `plot_heatmap()` with a sample
annotation strip) combine panels with `patchwork::wrap_plots()` when
`patchwork` is available, and otherwise emit a message and return the primary
panel alone. `plot_pca()` can return the underlying scores `data.frame`
(`return_data = TRUE`) with a `percentVar` attribute for fully custom plots.

### mod_context / mod_type filtering

The six `commaData`-driven plots (`plot_coverage`,
`plot_methylation_distribution`, `plot_pca`, `plot_genome_track`,
`plot_metagene`, `plot_tss_profile`) accept `mod_type`, `motif`, and
`mod_context` filter arguments and apply them through the shared
`.applySiteFilters()` helper before extracting data. `plot_tss_profile()`
additionally exposes `mod_context` (and `mod_type`, `sample`,
`regulatory_element`, `none`) as choices for both `color_by` and `facet_by`,
so a single call can split panels or hues by modification context.
`plot_methylation_distribution()` facets by `mod_type` automatically when more
than one modification type is present. `plot_volcano()` facets by
`mod_context` when that column exists with more than one level.

### Shared helpers and the mod-type palette

`R/plot_helpers.R` holds `.MOD_TYPE_PALETTE`, a fixed color map
(`6mA` = `#e41a1c`, `5mC` = `#377eb8`, `4mC` = `#4daf4a`), exposed through
`.modTypePalette()`, which falls back to `grey50` (with a warning) for unknown
modification types. `plot_genome_track()` and `plot_tss_profile()` use it for
their mod-type color scales. The helper `.simpleQcAssayLongData()` reshapes an
assay matrix to tidy long form, drops `NA` values, and joins the optional
`condition` column from `sampleInfo`; it is used by `plot_coverage()` and
`plot_methylation_distribution()`.

### Data sources per plot

- `plot_coverage()` reads `siteCoverage(object)`.
- `plot_methylation_distribution()` reads `methylation(object)`.
- `plot_pca()` reads M-values via [`mValues()`](features--qc-diagnostics), keeps
  complete-case sites, runs `stats::prcomp(center = TRUE, scale. = FALSE)`, and
  colors/shapes points by `sampleInfo` columns (`color_by` defaults to
  `condition`, falling back to `sample_name`).
- `plot_genome_track()` reads `methylation(object)` and `siteInfo()` for one
  chromosome/region and optionally overlays `annotation(object)` (or a supplied
  `GRanges`) as rectangles.
- `plot_metagene()` calls [`annotateSites()`](features--annotation) with
  `keep = "metagene"` to get normalized `frac_position` (0 = TSS, 1 = TTS),
  then bins and averages beta per sample.
- `plot_tss_profile()` calls [`annotateSites()`](features--annotation) with
  `keep = "proximity"` on 1-bp TSS points to get signed `rel_position`, keeps
  the nearest TSS per site within `window`, and optionally overlays a loess
  smooth.
- `plot_volcano()` consumes a
  [`results()`](differential-methylation/index.md) data.frame (requires
  `dm_delta_beta` and `dm_padj`), classifying sites as Hypermethylated,
  Hypomethylated, or Not significant.
- `plot_heatmap()` consumes both a
  [`results()`](differential-methylation/index.md) data.frame and the
  originating `commaData`; it maps result rows back to object rows through the
  integer row-index row names that `results()` preserves, selects the top
  `n_sites` by ascending `dm_padj`, orders by `dm_delta_beta`, and draws a
  `geom_tile` beta heatmap (blue-white-red diverging fill centered at 0.5).

### Data-source map

```mermaid
graph LR
  CD[commaData] --> COV[plot_coverage]
  CD --> DIST[plot_methylation_distribution]
  CD --> PCA[plot_pca]
  CD --> TRACK[plot_genome_track]
  CD --> META[plot_metagene]
  CD --> TSS[plot_tss_profile]
  MV[mValues] --> PCA
  CD --> MV
  ANN[annotateSites] --> META
  ANN --> TSS
  RES[results data.frame] --> VOLC[plot_volcano]
  RES --> HEAT[plot_heatmap]
  CD --> HEAT
```

## Integration points

- Six plots read [`commaData`](primitives--commadata) assays directly;
  `plot_volcano()` and `plot_heatmap()` consume
  [`results()`](differential-methylation/index.md), and `plot_heatmap()` also
  needs the source `commaData`.
- `plot_metagene()` and `plot_tss_profile()` depend on
  [`annotateSites()`](features--annotation) and a populated `annotation(object)`.
- `plot_pca()` depends on [`mValues()`](features--qc-diagnostics).
- The mod-type palette in `R/plot_helpers.R` is the single source of truth for
  modification-type colors across plots.
- Genome coordinates and sizes come from `siteInfo()` / `genomeSizes(object)`,
  never hardcoded (design D-009).
- A worked QC-and-plotting walkthrough is in
  [Getting started](overview--getting-started).

## Entry points for modification

- To recolor modifications everywhere, edit `.MOD_TYPE_PALETTE` in
  `R/plot_helpers.R`; do not hardcode colors in individual plot files.
- To add a new QC plot, follow the `.applySiteFilters()` +
  `.simpleQcAssayLongData()` pattern used by `plot_coverage()` and
  `plot_methylation_distribution()`.
- To add a new grouping or facet dimension to the spatial plots, extend the
  `color_by` / `facet_by` `match.arg` sets in `R/plot_tss_profile.R`.
- To change significance coloring or thresholds, edit the `sig_colors` map and
  category logic in `R/plot_volcano.R`.
- Preserve the integer row-index row-name contract in `R/plot_heatmap.R`
  (`.validateHeatmapResultRowIndices()`); do not replace result row names with
  display site keys.

## Key source files

| Path | Contents |
|---|---|
| `R/plot_coverage.R` | `plot_coverage()` |
| `R/plot_distribution.R` | `plot_methylation_distribution()` |
| `R/plot_pca.R` | `plot_pca()` |
| `R/plot_genome_track.R` | `plot_genome_track()` |
| `R/plot_metagene.R` | `plot_metagene()` |
| `R/plot_tss_profile.R` | `plot_tss_profile()` |
| `R/plot_volcano.R` | `plot_volcano()` |
| `R/plot_heatmap.R` | `plot_heatmap()`, `.validateHeatmapResultRowIndices()` |
| `R/plot_helpers.R` | `.MOD_TYPE_PALETTE`, `.modTypePalette()`, `.simpleQcAssayLongData()` |
