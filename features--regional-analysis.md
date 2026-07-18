# Regional analysis and export

Active contributors: carl-stone

## Purpose

The regional analysis and export functions move from single-site methylation
to genomic intervals and interoperable file output. `slidingWindow()` produces
per-position smoothed methylation tracks (with circular wrap-around for
bacterial chromosomes), `summarizeRegions()` aggregates site-level count
evidence over user-supplied regions, and `writeBED()` exports a single
sample's methylation to a BED9 track for genome browsers. All three read from
a [`commaData`](primitives--commadata) object and honor the shared site
filters.

## Directory layout

- `R/sliding_window.R` provides `slidingWindow()`.
- `R/summarizeRegions.R` provides `summarizeRegions()` and its internal
  helpers.
- `R/writeBED.R` provides `writeBED()` and the atomic writer.

## Key abstractions

| Function | Source | Returns | Role |
|---|---|---|---|
| `slidingWindow()` | `R/sliding_window.R` | tidy `data.frame`, one row per chrom x position x sample | Per-position smoothed beta with circular wrap |
| `summarizeRegions()` | `R/summarizeRegions.R` | tidy `data.frame`, one row per region x sample | Count-based aggregation over a `GRanges` |
| `writeBED()` | `R/writeBED.R` | invisibly the output path | BED9 export of one sample, optional itemRGB scale |

## How it works

### slidingWindow()

`slidingWindow(object, window, stat = c("median", "mean"), mod_type = NULL,
motif = NULL, mod_context = NULL, circular = NULL)` computes a per-position
sliding-window statistic of beta values for each sample. The smoothed value at
position `p` uses positions in `[p - floor(w/2), p + floor(w/2)]`. Genome sizes
come from `genomeSizes(object)`, which must be present; the function errors if
it is `NULL` or empty, and if `window` exceeds the smallest chromosome.

Because most genome positions have no site, each chromosome-sample beta vector
is sparse (mostly `NA`), and `zoo::rollapply` is called with `na.rm = TRUE` so
windows still yield a value where at least one site is present. Positions where
every site in the window is `NA` remain `NA`.

Circularity is resolved per chromosome:
- When `circular = NULL` (default), circularity is read from
  `seqinfo(object)`; chromosomes with missing circularity metadata are treated
  as circular, matching the package assumption for bacterial genomes.
- `circular = TRUE` or `FALSE` overrides `seqinfo` for all chromosomes.

For circular chromosomes the beta vector is padded by prepending the tail and
appending the head (each `floor(window/2)` long) before smoothing, so the
window at position 1 draws from positions near the chromosome end and vice
versa. The padded region is trimmed off afterward. `NaN` values (produced when
a window is entirely `NA`) are converted to `NA`. The statistic column is named
`window_median` or `window_mean` depending on `stat`.

### summarizeRegions()

`summarizeRegions(object, regions, min_sites = 1L, mod_type = NULL,
motif = NULL, mod_context = NULL)` is a descriptive regional summary, not a DMR
caller or a region-level statistical test. It requires the `mod_counts` and
`coverage` assays and errors if they are missing. Sites are matched to
`regions` (a `GRanges`) with `GenomicRanges::findOverlaps(..., ignore.strand =
TRUE)` after applying the site filters via `.siteFilterIndex()`.

For each region x sample it reports region coordinates and metadata (region
`mcols` are prefixed `region_`), `sample_name`, `n_sites`, summed count
evidence, and the primary statistic:

```
region_methylation = sum(mod_counts) / sum(valid_coverage)
```

where `valid_coverage` is the `coverage` assay restricted to sites with
non-missing modified counts and positive coverage (for modkit-style inputs this
corresponds to `Nvalid_cov = Nmod + Nother_mod + Ncanonical`). Regions with
fewer than `min_sites` usable sites report `NA` methylation. Regions with no
overlaps are retained with zero counts and `NA` methylation; an empty `regions`
input returns a typed zero-row `data.frame`. When present, `canonical_counts`
and `other_mod_counts` are summed into extra columns. `summarizeRegions()`
intentionally consumes the count assays rather than averaging beta values.

### writeBED()

`writeBED(object, file, sample, mod_type = NULL, rgb_scale = TRUE,
track_name = sample, track_description = "methylation beta values")` writes one
sample's per-site beta to a 9-column BED file for IGV, the UCSC Genome Browser,
or any browser supporting `itemRGB`. `sample` must match a column of
`methylation(object)`. The BED score (column 5) is `round(beta * 1000)` in the
range 0-1000, the standard methylation-BED convention. Positions are converted
from 1-based to 0-based half-open BED coordinates.

When `rgb_scale = TRUE` (default) the `itemRGB` column encodes a blue-to-red
gradient by score band: score <= 200 blue `0,0,255`; <= 400 blue-purple
`83,0,172`; <= 600 purple `167,0,85`; <= 800 red-purple `222,0,28`; else red
`250,0,0`. When `FALSE`, all rows use `0,0,0`. Sites with `NA` beta (below the
coverage threshold) are excluded; if none remain a warning is issued and an
empty track is written. Output is written to a temporary file in the
destination directory and moved into place only after a successful write
(`.writeBEDAtomic`), so failed writes never leave partial BED files.

## Integration points

- All three functions read [`commaData`](primitives--commadata) assays;
  `summarizeRegions()` specifically requires the count assays.
- Genome sizes always come from `genomeSizes(object)` /
  `seqlengths(object)`, never hardcoded (design D-009); `slidingWindow()`
  additionally reads circularity from `seqinfo(object)`.
- Site alignment for `summarizeRegions()` uses
  `GenomicRanges::findOverlaps()` plus the filter index, consistent with the
  package's overlap-based alignment contract.
- `slidingWindow()` is the circular-aware complement to
  [`coverageDepth()`](features--qc-diagnostics).
- `writeBED()` output and `slidingWindow()` tracks pair with
  [`plot_genome_track()`](features--visualization) for browser-style inspection.

## Entry points for modification

- To add a new window statistic, extend the `match.arg(stat)` set and the
  `stat_fn` selection in `slidingWindow()`; keep the circular padding logic
  intact.
- To add region-level outputs (for example beta averaging), extend
  `.summarizeRegionSample()` in `R/summarizeRegions.R` and update the empty
  output builder `.emptyRegionSummaryOutput()`.
- To change the BED color bands or add BED12 support, edit the `rgb`
  assignment and `bed_df` construction in `writeBED()`; preserve the atomic
  temp-file-then-rename pattern in `.writeBEDAtomic()`.

## Key source files

| Path | Contents |
|---|---|
| `R/sliding_window.R` | `slidingWindow()` |
| `R/summarizeRegions.R` | `summarizeRegions()`, `.regionSummaryFrame()`, `.emptyRegionSummaryOutput()`, `.summarizeRegionSample()` |
| `R/writeBED.R` | `writeBED()`, `.writeBEDAtomic()` |
