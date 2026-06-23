# By the numbers

Data collected on 2026-06-23.

## Size

commaKit spans 327 commits across 8 active months. The codebase is split across R source, test fixtures, generated Rd documentation, vignettes, and durable knowledge markdown.

### Lines of code by language

| Language | Files | Lines |
|---|---|---|
| R (source) | 37 | 11,060 |
| R (tests) | 42 | 11,907 |
| Rd (generated docs) | 70 | 4,179 |
| Rmd (vignettes) | 4 | 1,051 |
| Markdown (knowledge) | 11 | 1,843 |

```mermaid
xychart-beta
    title "Lines of code by language"
    x-axis ["R source", "R tests", "Rd docs", "Vignettes", "Knowledge md"]
    y-axis "Lines" 0 --> 12000
    bar [11060, 11907, 4179, 1051, 1843]
```

The test suite (11,907 lines) is larger than the source it exercises (11,060 lines), giving a test-to-source ratio above 1.0.

## Activity

### Commits per month

Eight months show commits across the project lifetime, with a three-year gap between February 2023 and March 2026.

| Month | Commits |
|---|---|
| 2022-06 | 34 |
| 2022-07 | 2 |
| 2022-12 | 9 |
| 2023-02 | 1 |
| 2026-03 | 98 |
| 2026-04 | 43 |
| 2026-05 | 93 |
| 2026-06 | 47 |

The post-gap revival (March 2026 onward) accounts for 281 of the 327 total commits, roughly 86%.

### Churn hotspots (last 90 days)

Files touched most frequently in the trailing 90 days. The differential methylation layer and its tests lead, followed by accessors and the commaData constructor.

| Touches | File |
|---|---|
| 26 | tests/testthat/test-diffMethyl.R |
| 24 | tests/testthat/test-commaData.R |
| 24 | R/accessors.R |
| 24 | NAMESPACE |
| 23 | R/diffMethyl.R |
| 23 | DESCRIPTION |
| 22 | tests/testthat/test-accessors.R |
| 22 | R/commaData_constructor.R |
| 21 | R/commaData_class.R |
| 20 | R/plot_tss_profile.R |
| 16 | tests/testthat/test-plot_pca.R |
| 16 | R/plot_pca.R |
| 16 | R/plot_metagene.R |
| 15 | tests/testthat/test-plot_coverage.R |
| 15 | tests/testthat/test-mValues.R |
| 15 | man/commaData-class.Rd |
| 15 | data-raw/create_example_data.R |
| 14 | tests/testthat/test-slidingWindow.R |
| 14 | tests/testthat/test-plot_tss_profile.R |
| 14 | data/comma_example_data.rda |

## Bot-attributed commits

Five commits are co-authored by bots, out of 327 total commits. That is approximately 1.5% of all commits. The remaining 98.5% are human-authored.

## Complexity

### Average file size by directory

| Directory | Files | Lines | Avg lines/file |
|---|---|---|---|
| R (source) | 37 | 11,060 | 299 |
| tests/testthat | 42 | 11,907 | 284 |
| man (Rd docs) | 70 | 4,179 | 60 |
| vignettes | 4 | 1,051 | 263 |
| dev/knowledge | 11 | 1,843 | 168 |

R source files average roughly 299 lines, while generated Rd documentation averages only 60 lines per file because each Rd covers a single exported symbol.

### Largest R files

The largest source file, `R/enrichment.R`, is more than three times the size of the second-largest file and is itself larger than several of the smaller source files combined.

| Lines | File |
|---|---|
| 1,562 | R/enrichment.R |
| 884 | R/accessors.R |
| 569 | R/plot_tss_profile.R |
| 561 | R/commaData_constructor.R |
| 481 | R/diffMethyl.R |
| 462 | R/annotateSites.R |
| 446 | R/parse_dorado.R |
| 419 | R/result_layers.R |
| 364 | R/assay_layers.R |
| 346 | R/commaData_class.R |
| 302 | R/results_methods.R |
| 302 | R/methylkit_wrapper.R |
| 293 | R/plot_genome_track.R |
| 273 | R/summarizeRegions.R |
