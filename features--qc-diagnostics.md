# QC and diagnostics

Active contributors: carl-stone

## Purpose

The QC and diagnostics functions summarize per-sample methylation and coverage
quality before differential analysis. They answer questions such as: are
samples covered deeply and consistently, do beta distributions look sane, does
methylation variance inflate at low depth, and do samples separate as expected
in reduced dimensions. All four functions operate directly on a
[`commaData`](primitives--commadata) object, respect the same
`mod_type` / `motif` / `mod_context` site filters used elsewhere in the
package, and return either tidy `data.frame`s or plain matrices that feed the
QC plots in [Visualization](features--visualization).

## Directory layout

QC and diagnostic logic lives in three files under `R/`:

- `R/methylome_summary.R` provides `methylomeSummary()`.
- `R/coverage_analysis.R` provides `coverageDepth()` and `varianceByDepth()`.
- `R/m_values.R` provides `mValues()`.

## Key abstractions

| Function | Source | Returns | Role |
|---|---|---|---|
| `methylomeSummary()` | `R/methylome_summary.R` | tidy `data.frame`, one row per sample | Per-sample beta and coverage summary stats |
| `coverageDepth()` | `R/coverage_analysis.R` | tidy `data.frame`, one row per window x sample | Windowed sequencing depth across the genome |
| `varianceByDepth()` | `R/coverage_analysis.R` | tidy `data.frame`, one row per coverage level x sample | Methylation variance as a function of depth |
| `mValues()` | `R/m_values.R` | numeric matrix (sites x samples) | Variance-stabilized M-value transform used by PCA |

## How it works

### methylomeSummary()

`methylomeSummary(object, mod_type = NULL, motif = NULL, mod_context = NULL)`
applies the shared `.applySiteFilters()` helper, then computes per-sample
statistics from `methylation(object)` (beta) and `siteCoverage(object)`
(depth). Beta summaries are computed over covered sites (non-`NA` beta after
the object's coverage threshold): `mean_beta`, `median_beta`, `sd_beta`, and
`frac_methylated` (fraction of covered sites with beta > 0.5). The count of
covered sites is `n_covered`, which is the denominator for beta summaries.
Coverage summaries (`mean_coverage`, `median_coverage`) are computed over
non-missing coverage values including sites whose beta is `NA` because they
fell below `minCoverage(object)`. Each row also carries `condition` (from
`sampleInfo` when present, else `NA`), `mod_type` (the label summarized, or
`"all"`), `n_sites`, `caller`, and `min_coverage`.

### coverageDepth()

`coverageDepth(object, window, method = c("mean", "median"),
log2_transform = FALSE)` bins each chromosome into non-overlapping windows of
`window` base pairs and aggregates the coverage assay within each window per
sample. Depth is only computed at positions with observed sites; windows with
no sites return `depth = NA`. When `genomeSizes(object)` is available, windows
are sized to fit chromosomes exactly (the final window may be short);
otherwise only the range spanned by observed sites is covered.
`coverageDepth()` always uses fixed coordinate bins and never wraps across the
origin, even for circular chromosomes; for circular smoothing use
[`slidingWindow()`](features--regional-analysis). Setting `log2_transform = TRUE`
adds a `log2_depth` column computed as `log2(depth + 1)`.

### varianceByDepth()

`varianceByDepth(object, coverage_bins = NULL, mod_type = NULL,
motif = NULL)` computes, for each exact integer coverage level, the variance
of beta values across sites at that depth for each sample. `coverage_bins`
restricts the depth levels considered (for example `5:30`); when `NULL` all
observed levels are used. Levels with fewer than two sites report
`variance = NA`. This diagnoses whether low-coverage sites carry inflated
methylation variance and helps justify a coverage threshold.

### mValues() and why M-values for PCA

`mValues(object, alpha = 0.5, mod_type = NULL, motif = NULL,
mod_context = NULL)` converts per-site beta and depth into M-values with a
pseudocount-offset log2 ratio:

```
M = log2( (M_reads + alpha) / (U_reads + alpha) )
```

where `M_reads` and `U_reads` are modified and canonical/unmodified read
counts taken from the count assays when available. For legacy or
probability-only objects, counts are reconstructed as `round(beta * coverage)`
as a documented fallback. Modified reads are clamped to `[0, coverage]` and
unmodified reads to `>= 0` so malformed objects cannot produce negative counts
or `NaN`. Sites with zero coverage or `NA` beta return `NA`.

The pseudocount `alpha` (default `0.5`, corresponding to a symmetric
`Beta(alpha, alpha)` prior) must be strictly positive; it prevents `-Inf` or
`NaN` at beta = 0 or beta = 1. Positive M-values indicate hypermethylation,
negative indicate hypomethylation, and zero corresponds to beta approximately
0.5. Beta values are bounded in `[0, 1]` and have strongly non-constant
variance near the boundaries, which distorts Euclidean distances. M-values are
variance-stabilized on an unbounded log scale, making them better suited to
distance-based methods such as PCA and hierarchical clustering. This is why
`plot_pca()` transforms beta to M-values via `mValues()` before running
`prcomp()`.

## Integration points

- All four functions consume the [`commaData`](primitives--commadata)
  assays: `methylation` (beta), `coverage` (via `siteCoverage()`), and, for
  `mValues()`, the optional `mod_counts` / `canonical_counts` /
  `other_mod_counts` count assays.
- `mValues()` is called internally by `plot_pca()` in `R/plot_pca.R`.
- `methylomeSummary()` and `varianceByDepth()` tables pair naturally with
  `plot_methylation_distribution()` and `plot_coverage()` for visual QC; see
  [Visualization](features--visualization).
- `coverageDepth()` cross-references [`slidingWindow()`](features--regional-analysis)
  for the circular-genome case.
- Genome sizes come from `Seqinfo` / `seqlengths(object)` via
  `genomeSizes(object)`, never from hardcoded organism values (design D-009).
- A worked QC-then-plotting example is in
  [Getting started](overview--getting-started).

## Entry points for modification

- To add a new per-sample statistic, extend the per-sample `data.frame`
  assembled in the `lapply` over samples in `methylomeSummary()`.
- To change binning behavior or add strand-aware windows, edit the window
  breakpoint construction in `coverageDepth()`.
- To change the M-value formula or the count-resolution fallback, edit the
  `.resolveCountMatrices()` call and the final `log2(...)` expression in
  `mValues()`; keep the clamping and `NA` handling intact.
- Site filtering is centralized in `.applySiteFilters()`; do not reimplement
  `mod_type` / `motif` / `mod_context` handling per function.

## Key source files

| Path | Contents |
|---|---|
| `R/methylome_summary.R` | `methylomeSummary()` |
| `R/coverage_analysis.R` | `coverageDepth()`, `varianceByDepth()` |
| `R/m_values.R` | `mValues()` |
