# By the numbers

Data collected on 2026-06-27.

This page records the measurable size and shape of the commaKit codebase at version 0.2.0. The figures come from the package source tree, the `DESCRIPTION` file, and the `NAMESPACE` file.

## Size

commaKit is a mid-sized R package whose test code is slightly larger than its source code.

| Metric | Count |
|---|---|
| R source files (`R/`) | 38 |
| R source lines | 11,748 |
| Test files (`tests/testthat/`) | 45 |
| Test lines | 12,621 |
| Vignettes (`.Rmd`) | 4 |
| Generated help pages (`man/*.Rd`) | 70 |
| Exported symbols (`NAMESPACE`) | 49 |

The line counts for source and test code sit close together, with the test suite slightly ahead.

```mermaid
xychart-beta horizontal
    title "Lines of code: source vs tests"
    x-axis ["R source", "Tests"]
    y-axis "Lines" 0 --> 13000
    bar [11748, 12621]
```

## Test-to-code ratio

The test suite contains 12,621 lines against 11,748 lines of source, a ratio of about 1.07 to 1. Having more test lines than implementation lines is unusual for an R package and reflects a deliberate, heavy investment in testing. The project's own roadmap frames test quality as the current priority, so the high ratio is consistent with stated intent rather than incidental.

## Complexity

A small number of files account for a large share of the source. The sizes below are on-disk byte sizes read from `R/`.

| File | Approx. size | Role |
|---|---|---|
| `R/enrichment.R` | ~58 KB | GO/KEGG enrichment analysis |
| `R/accessors.R` | ~33 KB | S4 accessors for `commaData` |
| `R/commaData_constructor.R` | ~25 KB | object construction and parsing entry point |
| `R/plot_tss_profile.R` | ~22 KB | TSS profile plotting |
| `R/diffMethyl.R` | ~21 KB | differential methylation testing |
| `R/annotateSites.R` | ~18 KB | site annotation via `findOverlaps()` |
| `R/logger.R` | ~16 KB | logging utilities |

`R/enrichment.R` is by some margin the largest file, larger than the next two files combined.

## Dependencies

commaKit keeps a small required footprint and pushes optional functionality into suggested packages.

| Category | Count |
|---|---|
| `Imports` (required) | 12 |
| `Suggests` (optional) | 20 |

The required imports are BiocGenerics, GenomicRanges, GenomeInfoDb, IRanges, S4Vectors, SummarizedExperiment, zoo, ggplot2, grDevices, methods, stats, and utils. Optional backends and tooling (for example methylKit, limma, clusterProfiler, KEGGREST, Rsamtools, and the vignette toolchain) live in `Suggests` so that the core package stays light.

## A note on commit history

The local checkout is a squashed single-commit snapshot, so per-week commit activity and contributor-level history are not derivable here and are not reported. The meaningful timeline is the version history, which is recorded in `NEWS.md` and narrated on the [lore](lore) page.
