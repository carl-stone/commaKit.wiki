# Regional analysis and export

Active contributors: Carl Stone

## Purpose

These functions move from per-site values to regional views and to interoperable output. `slidingWindow()` smooths methylation along the genome, `summarizeRegions()` aggregates count evidence over user-supplied regions, and `writeBED()` exports per-site beta values to a BED9 file for genome browsers. All three operate on a [commaData](primitives--commadata) object and read genome sizes from `Seqinfo`/`seqlengths()` rather than hardcoding any organism.

## Key functions

| Function | File | Description |
|---|---|---|
| `slidingWindow()` | `R/sliding_window.R` | Per-sample sliding-window median or mean of beta values along each chromosome, with circular wrap-around. |
| `summarizeRegions()` | `R/summarizeRegions.R` | Aggregates count evidence over user-supplied `GRanges` regions and reports count-based regional methylation per region and sample. |
| `writeBED()` | `R/writeBED.R` | Writes per-site beta for one sample to a BED9 file, with an optional blue-to-red `itemRGB` methylation scale. |

## How it works

### slidingWindow()

`slidingWindow()` builds, per chromosome and sample, a full-length beta vector of length `seqlengths(object)[chrom]` that is `NA` at every position with no site, then applies `zoo::rollapply()` with `na.rm = TRUE`. The window statistic is selected by `stat` (`median`, default, or `mean`) and the centered window has the requested `window` width in base pairs. Sites can be restricted with `mod_type`, `motif`, and `mod_context` before smoothing.

Circular genomes are handled explicitly: when `circular = NULL` (default) circularity is read from `isCircular(seqinfo(object))` per chromosome, with missing values treated as circular (the package assumption for bacterial genomes). For a circular chromosome the vector is padded by prepending its tail and appending its head before `rollapply()`, so the window at position 1 can draw from positions near the chromosome end and vice versa. Setting `circular = TRUE`/`FALSE` overrides the seqinfo metadata for all chromosomes. The window cannot exceed the smallest chromosome size. The output is a tidy data frame with `chrom`, `position`, `sample_name`, and a `window_median` or `window_mean` column; positions where every site in the window is `NA` remain `NA`.

### summarizeRegions()

`summarizeRegions()` is a descriptive regional summary, not a DMR caller or region-level statistical test. It requires the `mod_counts` and `coverage` assays and overlaps the supplied `regions` against `rowRanges(object)` with `GenomicRanges::findOverlaps(ignore.strand = TRUE)`. For each region and sample it sums modified counts and valid coverage over usable overlapping sites and computes:

```
region_methylation = sum(mod_counts) / sum(valid_coverage)
```

where valid coverage counts only sites with non-missing modified counts and positive coverage. The `min_sites` argument sets how many usable sites a region needs before reporting methylation (otherwise `NA`). Regions with no overlaps are retained with zero counts and `NA` methylation, and `canonical_counts` / `other_mod_counts` totals are added when those assays are present. An empty `regions` input returns a typed zero-row data frame. Optional `mod_type`/`motif`/`mod_context` filters are validated, so misspelled values are errors.

### writeBED()

`writeBED()` exports one sample (validated against `methylation(object)` column names) to a 9-column BED file. Sites can be filtered by `mod_type`. The BED score field is `round(beta * 1000)` (0-1000), the standard methylation BED convention. With `rgb_scale = TRUE` (default) the `itemRGB` column follows a blue-to-red gradient binned by score (`<=200` blue, `<=400` blue-purple, `<=600` purple, `<=800` red-purple, otherwise red); with `rgb_scale = FALSE` all rows are `0,0,0`. Sites with `NA` methylation are excluded. The file is written atomically: content goes to a temporary file in the destination directory and is renamed into place only on success, so failed writes never leave a partial BED file.

```mermaid
flowchart TD
  CD[commaData] --> SW[slidingWindow: per-position median/mean, circular wrap]
  CD --> SR[summarizeRegions: sum counts over GRanges regions]
  CD --> WB[writeBED: per-site beta to BED9]
  SW --> SWO[tidy data.frame: chrom, position, sample_name, window_stat]
  SR --> SRO[data.frame: region x sample, region_methylation]
  WB --> WBO[BED9 file with optional itemRGB scale]
  SI[seqlengths / Seqinfo isCircular] --> SW
```

## Integration points

- All three functions read genome sizes and circularity from `Seqinfo`/`seqlengths(object)`; see [Design decisions](background--design-decisions) (D-009 seqinfo genome size).
- They share the `mod_type`/`motif`/`mod_context` site-filtering model used across [commaData](primitives--commadata) accessors and plots.
- `summarizeRegions()` depends on the count-evidence assays (`mod_counts`, `coverage`, and optionally `canonical_counts`/`other_mod_counts`) populated during import.
- `slidingWindow()` output pairs naturally with the genome-track view in [Visualization](features--visualization), and BED files produced by `writeBED()` load into IGV or the UCSC Genome Browser.

## Entry points for modification

- Add window statistics or change circular padding in `slidingWindow()` (`R/sliding_window.R`).
- Change the regional methylation formula or per-sample aggregation in the `.summarizeRegionSample()` helper (`R/summarizeRegions.R`).
- Adjust the BED score scaling or `itemRGB` colour bins in `writeBED()` (`R/writeBED.R`); the atomic write logic lives in `.writeBEDAtomic()`.

## Key source files

| File | Role |
|---|---|
| `R/sliding_window.R` | `slidingWindow()` smoothing with circular wrap-around. |
| `R/summarizeRegions.R` | `summarizeRegions()` plus region-frame and per-sample aggregation helpers. |
| `R/writeBED.R` | `writeBED()` and the atomic BED writer helper. |
