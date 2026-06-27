# By the numbers

Data collected on 2026-06-27.

## Size

commaKit spans 333 commits across 8 active months. The codebase is split across R source, test fixtures, generated Rd documentation, vignettes, and durable knowledge markdown.

### Lines of code by language

| Language | Files | Lines |
|---|---|---|
| R (source) | 38 | 11,779 |
| R (tests) | 43 | 12,214 |
| Rd (generated docs) | 70 | 4,192 |
| Rmd (vignettes) | 4 | 1,051 |
| Markdown (knowledge) | 11 | 1,855 |

```mermaid
xychart-beta
    title "Lines of code by language"
    x-axis ["R source", "R tests", "Rd docs", "Vignettes", "Knowledge md"]
    y-axis "Lines" 0 --> 13000
    bar [11779, 12214, 4192, 1051, 1855]
```

The test suite (12,214 lines) is larger than the source it exercises (11,779 lines), giving a test-to-source ratio above 1.0. `R/logger.R` (650 lines) recently grew to add sensitive-field redaction, and is paired with `tests/testthat/test-logger.R` (466 lines). The agent-readiness guardrail script, `inst/scripts/readiness-checks.R` (222 lines), lives under `inst/` rather than `R/` and has its own `tests/testthat/test-readiness-checks.R` (79 lines).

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
| 2026-06 | 53 |

The post-gap revival (March 2026 onward) accounts for 287 of the 333 total commits, roughly 86%.

### Churn hotspots (last 90 days)

Files touched most frequently in the trailing 90 days. The differential methylation tests and `DESCRIPTION` lead after recent dependency and tooling edits, with the core container and accessor layers close behind.

| Touches | File |
|---|---|
| 25 | tests/testthat/test-diffMethyl.R |
| 25 | DESCRIPTION |
| 23 | R/accessors.R |
| 22 | tests/testthat/test-commaData.R |
| 22 | R/diffMethyl.R |
| 22 | R/commaData_constructor.R |
| 22 | NAMESPACE |
| 21 | tests/testthat/test-accessors.R |
| 20 | R/plot_tss_profile.R |
| 20 | R/commaData_class.R |
| 18 | .Rbuildignore |
| 15 | tests/testthat/test-mValues.R |
| 14 | tests/testthat/test-plot_pca.R |
| 14 | tests/testthat/test-plot_coverage.R |
| 14 | man/commaData-class.Rd |
| 14 | data-raw/create_example_data.R |
| 14 | R/plot_metagene.R |
| 13 | tests/testthat/test-slidingWindow.R |
| 13 | tests/testthat/test-plot_tss_profile.R |
| 13 | data/comma_example_data.rda |

## Bot-attributed commits

Thirteen commits are co-authored by bots (`factory-droid[bot]` plus one `commaBot[bot]`), out of 333 total commits. That is approximately 3.9% of all commits. This is a lower bound on AI-assisted work, since inline AI tools that leave no `Co-authored-by` trace are not counted.

## Complexity

### Average file size by directory

| Directory | Files | Lines | Avg lines/file |
|---|---|---|---|
| R (source) | 38 | 11,779 | 310 |
| tests/testthat | 43 | 12,214 | 284 |
| man (Rd docs) | 70 | 4,192 | 60 |
| vignettes | 4 | 1,051 | 263 |
| dev/knowledge | 11 | 1,855 | 169 |

R source files average roughly 310 lines, while generated Rd documentation averages only 60 lines per file because each Rd covers a single exported symbol.

### Largest R files

The largest source file, `R/enrichment.R`, is more than three times the size of the second-largest file and is itself larger than several of the smaller source files combined.

| Lines | File |
|---|---|
| 1,562 | R/enrichment.R |
| 884 | R/accessors.R |
| 650 | R/logger.R |
| 613 | R/commaData_constructor.R |
| 569 | R/plot_tss_profile.R |
| 481 | R/diffMethyl.R |
| 462 | R/annotateSites.R |
| 449 | R/parse_dorado.R |
| 419 | R/result_layers.R |
| 364 | R/assay_layers.R |
| 346 | R/commaData_class.R |
| 302 | R/results_methods.R |
| 302 | R/methylkit_wrapper.R |
| 293 | R/plot_genome_track.R |
