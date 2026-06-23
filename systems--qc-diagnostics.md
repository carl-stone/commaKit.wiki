# QC and diagnostics

commaKit provides a suite of QC, diagnostic, regional summary, and export utilities that operate on a `commaData` object. `methylomeSummary()` produces per-sample beta and coverage statistics, `coverageDepth()` and `varianceByDepth()` diagnose sequencing depth and its effect on variance, `mValues()` computes variance-stabilized M-values, `slidingWindow()` smooths methylation along the genome, `summarizeRegions()` aggregates count evidence over user-supplied regions, and `writeBED()` exports per-site beta values in BED9 format for genome browsers.

## Purpose

Before differential methylation testing, users need to assess data quality: is coverage sufficient and consistent, do low-coverage sites have inflated variance, do samples separate by condition in methylation space. After testing, users may want regional summaries or genome-browser export. This layer provides those tools without imposing a specific workflow, returning tidy data.frames or matrices that feed directly into the plot functions (see [visualization.md](systems--visualization)) or external tools.

## Key abstractions

| Abstraction | Description |
|---|---|
| `methylomeSummary()` | Per-sample summary data.frame with beta statistics (`mean_beta`, `median_beta`, `sd_beta`, `frac_methylated`), coverage statistics (`mean_coverage`, `median_coverage`), site counts, caller, and `min_coverage`. |
| `coverageDepth()` | Windowed average or median sequencing depth per chromosome per sample. Uses fixed genomic bins from `genomeSizes(object)`, with optional log2 transform. |
| `varianceByDepth()` | Beta variance as a function of exact coverage level, per sample. Diagnoses whether low-coverage sites have inflated variance. |
| `mValues()` | Pseudocount-offset logit transformation of beta values into M-values. Uses count assays when available, reconstructs from `round(beta * coverage)` as a documented fallback. Positive = hypermethylation, negative = hypomethylation, zero ~ beta 0.5. |
| `slidingWindow()` | Per-position sliding window median or mean of beta values along each chromosome. Supports circular genome wrap-around via `seqinfo(object)` or explicit `circular` argument. Uses `zoo::rollapply`. |
| `summarizeRegions()` | Aggregates site-level count evidence over user-supplied `GRanges` regions. Reports `region_methylation = sum(mod_counts) / sum(valid_coverage)` per region per sample. Descriptive, not a DMR caller. |
| `writeBED()` | Exports per-site beta values for a single sample to a 9-column BED file with an `itemRGB` blue-to-red gradient. Atomic write via temp file and rename. |

## How it works

### Per-sample summaries

`methylomeSummary()` iterates over sample columns, computing beta statistics over covered sites (non-`NA` beta after the coverage threshold) and coverage statistics over non-missing coverage values for retained sites (including sites whose beta is `NA` because they fell below `min_coverage`). It supports `mod_type`, `motif`, and `mod_context` filters via `.applySiteFilters()`. The result is a tidy data.frame with one row per sample, ready for `ggplot2` or tabular reporting.

### Coverage diagnostics

`coverageDepth()` bins each chromosome into non-overlapping windows of a user-specified size (in bp), computes the mean or median coverage of observed methylation sites within each window, and returns a data.frame with one row per (chromosome window, sample). Windows with no sites return `NA`. It uses `genomeSizes(object)` to size bins exactly to chromosomes. It does not wrap bins across the origin even for circular chromosomes. For circular smoothing across boundaries, use `slidingWindow()`.

`varianceByDepth()` groups sites by exact coverage level (or user-specified `coverage_bins`) and computes the variance of beta values at each level per sample. Sites with fewer than 2 observations at a level return `NA` variance. This is the primary tool for deciding whether a `min_coverage` threshold is appropriate.

### M-values

`mValues()` computes `log2((M_reads + alpha) / (U_reads + alpha))` where `M_reads` and `U_reads` come from count assays (`mod_counts`, `canonical_counts`) when available, or are reconstructed from `round(beta * coverage)` as a documented fallback. The pseudocount `alpha` (default 0.5) corresponds to a symmetric Beta prior and prevents infinite values at beta 0 or 1. Sites with zero coverage or `NA` beta return `NA`. Counts are clamped to the physically possible range to guard against malformed objects. The result is a numeric matrix with the same dimensions and dimnames as `methylation(object)` (or the filtered subset). `plot_pca()` uses `mValues()` internally for variance-stabilized PCA.

### Sliding window smoothing

`slidingWindow()` builds a full-length beta vector per chromosome (1 to `genomeSizes(object)[chr]`, `NA` where no site), then applies `zoo::rollapply` with a centered window and `na.rm = TRUE` so windows spanning empty regions still produce a value where at least one site is present. Circular chromosomes (detected from `seqinfo(object)` or overridden by the `circular` argument) are padded by prepending the chromosome tail and appending the head so windows at the origin wrap correctly. Positions where every site in the window is `NA` remain `NA`. Genome sizes must be present; the function errors if `genomeSizes(object)` is empty.

### Regional summaries

`summarizeRegions()` overlaps user-supplied `GRanges` regions against `rowRanges(object)` using `GenomicRanges::findOverlaps()` with `ignore.strand = TRUE`. For each region and sample, it sums `mod_counts` and `valid_coverage` (coverage for sites with non-missing modified counts and positive coverage) and computes `region_methylation = sum(mod_counts) / sum(valid_coverage)`. Regions with fewer than `min_sites` usable sites return `NA` methylation. When `canonical_counts` or `other_mod_counts` assays are present, their totals are included as additional columns. Regions with no overlaps are retained with zero counts and `NA` methylation. This is a descriptive summary, not a DMR caller or region-level statistical test.

### BED export

`writeBED()` writes per-site beta values for a single sample to a BED9 file with a track header. The BED score field (column 5) contains `round(beta * 1000)` (range 0 to 1000). The `itemRGB` column encodes a blue-to-red gradient (blue at score 200, red at score 1000) when `rgb_scale = TRUE`. Sites with `NA` methylation are excluded. The write is atomic: content is written to a temp file in the destination directory and renamed into place only on success, so failed writes do not leave partial files. Positions are converted from 1-based to BED's 0-based half-open convention.

## Integration points

- All functions consume `commaData` accessors (`methylation()`, `siteCoverage()`, `siteInfo()`, `sampleInfo()`, `genomeSizes()`, `modCounts()`, `canonicalCounts()`). See [comma-data.md](systems--comma-data).
- `mValues()` is used by `plot_pca()` for variance-stabilized PCA. See [visualization.md](systems--visualization).
- `methylomeSummary()` output feeds directly into QC plots; `coverageDepth()` and `varianceByDepth()` are designed to be plotted by `plot_coverage()` and custom ggplot code.
- `slidingWindow()` and `summarizeRegions()` use `genomeSizes(object)` and `rowRanges(object)` for coordinate handling, never hardcoded organism values.
- These utilities fit into the QC and exploration phases of the workflow documented in [analysis-workflow.md](features--analysis-workflow) and the system architecture in [architecture.md](overview--architecture).

## Entry points for modification

- To add a new per-sample statistic, extend the `data.frame()` construction inside the `lapply()` loop in `methylomeSummary()`.
- To change the M-value pseudocount default or count reconstruction logic, edit `mValues()` in `R/m_values.R`.
- To change the sliding window statistic or circular padding, edit the `zoo::rollapply` call and padding logic in `slidingWindow()`.
- To add a new regional summary statistic beyond the count-based ratio, extend `.summarizeRegionSample()` in `R/summarizeRegions.R`.
- To change the BED color gradient or column layout, edit the `rgb` assignment and `bed_df` construction in `writeBED()`.
- To change coverage binning or aggregation, edit the windowing loop in `coverageDepth()`.

## Key source files

| File | Role |
|---|---|
| `R/methylome_summary.R` | `methylomeSummary()` per-sample beta and coverage statistics. |
| `R/coverage_analysis.R` | `coverageDepth()` windowed depth and `varianceByDepth()` variance-by-coverage diagnostics. |
| `R/m_values.R` | `mValues()` pseudocount-offset logit M-value transformation. |
| `R/sliding_window.R` | `slidingWindow()` per-position smoothed beta with circular wrap-around. |
| `R/summarizeRegions.R` | `summarizeRegions()` count-based regional methylation aggregation. |
| `R/writeBED.R` | `writeBED()` atomic BED9 export with itemRGB gradient. |

## Contributors

- Carl
