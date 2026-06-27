# Quality control

Active contributors: Carl Stone

Quality control summarizes coverage and methylation distributions before any statistical testing, so problems such as uneven depth, low covered-site counts, or coverage-driven variance are caught early. The QC functions take a `commaData` object and return tidy `data.frame` summaries or a numeric matrix; the QC plots render those summaries as figures.

## Purpose

Provide per-sample and per-depth diagnostics of a `commaData` object. These functions answer practical questions: how deep is each sample, how many sites are covered, how do beta values distribute, and do low-coverage sites inflate methylation variance. They also produce the variance-stabilized M-value matrix used by distance-based plots.

## Key functions

| Function | File | Description |
|---|---|---|
| `methylomeSummary()` | `R/methylome_summary.R` | Per-sample beta and coverage summary statistics as a tidy `data.frame` |
| `coverageDepth()` | `R/coverage_analysis.R` | Windowed sequencing depth across the genome per sample |
| `varianceByDepth()` | `R/coverage_analysis.R` | Methylation beta variance as a function of coverage level |
| `mValues()` | `R/m_values.R` | Variance-stabilized M-value matrix from beta values and read counts |
| `plot_coverage()` | `R/plot_coverage.R` | Coverage diagnostic figure (see [Visualization](features--visualization)) |
| `plot_methylation_distribution()` | `R/plot_distribution.R` | Beta distribution figure (see [Visualization](features--visualization)) |
| `plot_pca()` | `R/plot_pca.R` | Sample PCA on M-values (see [Visualization](features--visualization)) |

## How it works

The tabular QC functions all accept the shared `mod_type`, `motif`, and (where applicable) `mod_context` filters, apply them through the package's site-filtering helper, then compute statistics over the filtered `methylation()` and `siteCoverage()` matrices.

```mermaid
graph TD
    CD[commaData] --> MS[methylomeSummary]
    CD --> CDp[coverageDepth]
    CD --> VBD[varianceByDepth]
    CD --> MV[mValues]
    MS --> PD[plot_methylation_distribution]
    CDp --> PC[plot_coverage]
    MV --> PP[plot_pca]
```

### methylomeSummary

`methylomeSummary()` (`R/methylome_summary.R`) returns one row per sample with `n_sites`, `n_covered` (sites with non-`NA` beta after the coverage threshold), `mean_beta`, `median_beta`, `sd_beta`, `frac_methylated` (the fraction of covered sites with beta > 0.5), and `mean_coverage`/`median_coverage`. Beta summaries are computed over covered sites only, while coverage summaries use all non-missing coverage values including sites whose beta is `NA` because they fell below `min_coverage`. The `condition`, `caller`, and `min_coverage` columns are carried through from the object's metadata when present.

### coverageDepth and varianceByDepth

`coverageDepth()` (`R/coverage_analysis.R`) bins the genome into non-overlapping windows of the requested size and reports mean or median depth per window per sample, with optional `log2(depth + 1)` transformation. When genome sizes are available from `genomeSizes(object)` windows are sized to fit each chromosome exactly; otherwise only the range spanned by observed sites is covered. Depth is computed only at observed methylation sites, and windows with no sites are `NA`. This function uses fixed coordinate bins and does not wrap across the origin even for circular chromosomes; circular smoothing belongs to `slidingWindow()` (see [Regional analysis and export](features--regional-analysis-and-export)).

`varianceByDepth()` (`R/coverage_analysis.R`) computes the variance of beta values across sites at each exact coverage level, per sample, returning `coverage`, `sample_name`, `variance`, and `n_sites`. Levels with fewer than two sites return `NA` variance. This diagnoses whether low-coverage sites carry inflated variance and helps justify the `min_coverage` threshold.

### M-values

`mValues()` (`R/m_values.R`) converts beta values and read depth into M-values using a pseudocount-offset log ratio:

```
M = log2((M_reads + alpha) / (U_reads + alpha))
```

`M_reads` and `U_reads` are observed modified and canonical read counts when the count assays are available; for probability-only or legacy objects they are reconstructed from `round(beta * coverage)` as a documented fallback. The default pseudocount is `alpha = 0.5`, corresponding to a symmetric Beta(alpha, alpha) prior, which prevents infinite values at beta of 0 or 1. Counts are clamped to the physically possible range, and sites with zero coverage or `NA` beta return `NA`. Positive M-values indicate hypermethylation, negative values hypomethylation, and zero corresponds to beta near 0.5. M-values are variance-stabilized relative to beta and are preferred for distance-based methods, which is why `plot_pca()` computes M-values internally before running PCA.

## Integration points

QC runs on the object produced by [Data import](features--data-import) and uses the `methylation` and `coverage` assays plus the `caller` and `min_coverage` metadata documented on the [commaData](primitives--commadata) page. The QC plots are covered on the [Visualization](features--visualization) page rather than here; `plot_coverage()` consumes `coverageDepth()`-style depth data, `plot_methylation_distribution()` consumes beta distributions, and `plot_pca()` consumes the `mValues()` matrix. Coverage-level diagnostics inform the `min_coverage` choice described in [Configuration](reference--configuration).

## Entry points for modification

To add a per-sample QC metric, extend `methylomeSummary()` in `R/methylome_summary.R` by adding a column inside the per-sample `lapply`, keeping the covered-site versus non-missing-coverage distinction intact. To change the M-value transform or pseudocount handling, edit `mValues()` in `R/m_values.R`, and update `plot_pca()` if the matrix contract changes. New windowed depth diagnostics belong in `R/coverage_analysis.R` alongside `coverageDepth()`.

## Key source files

| File | Role |
|---|---|
| `R/methylome_summary.R` | Per-sample beta/coverage summary statistics |
| `R/coverage_analysis.R` | Windowed depth and variance-by-depth diagnostics |
| `R/m_values.R` | M-value transformation for distance-based analyses |
