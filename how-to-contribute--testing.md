# Testing

commaKit uses `testthat` edition 3. Tests are behavior-contract tests: they check object classes and important values, not just that code runs. There are 45 test files in `tests/testthat/`, covering the core class, accessors, parsers, `annotateSites()`, `diffMethyl()`, `enrichMethylation()`, plots, assay and result layers, integration, vignettes, and project metadata.

## Where tests live

All tests are in `tests/testthat/`. Test files mirror their source function names:

- `R/diffMethyl.R` -> `tests/testthat/test-diffMethyl.R`
- `R/annotateSites.R` -> `tests/testthat/test-annotateSites.R`

The convention is `test-functionName.R`. Each file must be runnable on its own, with no hidden dependence on test order.

## Helper fixtures

Shared fixtures reused across files belong in `tests/testthat/helper-commaData-fixtures.R`. Reuse these before creating new ad hoc data. Keep fixtures deterministic and small. Test rules are in `tests/AGENTS.md` and `tests/testthat/AGENTS.md`.

## Validation commands

Run the narrowest command that proves the change, and record the exact command and result in the PR body or worker report.

```bash
# Full suite
Rscript -e "devtools::test()"

# Filtered by area
Rscript -e "devtools::test(filter = 'annotateSites')"

# Single file
Rscript -e "testthat::test_file('tests/testthat/test-annotateSites.R')"
```

Escalate to `Rscript -e "devtools::document()"` after roxygen edits, and to `Rscript -e "devtools::check(build_args = c('--no-build-vignettes'))"` or `Rscript -e "devtools::check()"` for package metadata, examples, vignettes, dependencies, or broad API changes.

## Test-timing report

`dev/test-timing.R` runs each test file individually and reports per-file duration:

```bash
Rscript dev/test-timing.R
```

It prints a summary and the ten slowest files, and writes `test-timing-report.csv`. CI uploads a timing report as an artifact on every push and PR (see `test-timing.yaml` in [tooling](how-to-contribute--tooling)). Use it to catch a test file that has become slow.

## What the suite enforces

Key behaviors the suite locks in:

- **S4 validity.** `commaData` stores genomic sites in `rowRanges()` as 1-bp `GRanges`. Validity rejects any range with width != 1, and enforces `mod_type` factor levels, beta in `[0, 1]`, and counts not exceeding coverage. Covered in `tests/testthat/test-commaData.R`.
- **List-column annotation.** `annotateSites()` keeps all associations as list-columns (`CharacterList`, `IntegerList`, `NumericList`) and never collapses to a single closest feature. Covered in `tests/testthat/test-annotateSites.R`.
- **Per-`mod_context` differential methylation.** `diffMethyl()` groups and tests by `mod_context`, reports effect sizes on the beta scale (0-1), and behaves clearly on insufficient data. Covered in `tests/testthat/test-diffMethyl.R`.
- **Genome-wide multiple-testing correction.** Adjusted p-values are computed genome-wide across all tested contexts in a call, not per context.

For S4 objects, assert assays, `rowRanges()`, `sampleInfo()`, `siteInfo()`, `modTypes()`, `modContexts()`, `assayLayers()`, and `resultLayers()` as relevant. Match stable message fragments for warnings and errors, and use tolerance helpers rather than exact floating-point equality.

## Known coverage gaps

Two areas are deliberately incomplete:

- **Real-data parser fixtures.** Parser tests cover many synthetic edge cases (blank fields, delimiter shapes, count-based beta, zero-coverage drops, Dorado CIGAR/MM/ML edge cases) but not real production caller files, unexpected chromosome names, or Megalodon edge cases beyond basic input.
- **Performance at scale.** The memory footprint and runtime of the constructor, `validObject()`, `diffMethyl()`, and `slidingWindow()` at large site counts are not yet benchmarked.

The historical audit and the live gap list are in `dev/knowledge/test-quality.md`. For traps that interact with testing, see [pitfalls](background--pitfalls).
