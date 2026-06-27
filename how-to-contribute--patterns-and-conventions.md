# Patterns and conventions

This page captures the coding patterns, naming rules, and cross-cutting conventions that recur throughout commaKit. Following them keeps changes idiomatic and keeps the package passing `R CMD check` and `BiocCheck`.

## Naming conventions

The package uses two function-naming styles on purpose (design decision D-010 in [design decisions](background--design-decisions)):

| Kind | Style | Examples |
|---|---|---|
| Analysis functions | `verbNoun()` camelCase | `annotateSites()`, `diffMethyl()`, `filterResults()` |
| Plot functions | `plot_noun()` snake_case | `plot_volcano()`, `plot_pca()`, `plot_genome_track()` |
| Arguments | snake_case | `mod_type`, `min_coverage`, `delta_beta` |
| Internal functions | `.` prefix | `.parseModkit()`, `.addAssayLayer()`, `.checkModTypeValues()` |

The `.lintr` config (`object_name_linter`) explicitly allows `snake_case`, `camelCase`, `dotted.case`, and the internal `^\.[A-Za-z]...` pattern, so all four coexist without lint errors.

## Core contracts to preserve

These are non-negotiable behaviors enforced by tests and validity checks. Changing them requires updating validity, accessors, tests, and docs together.

1. **Genomic positions live in `rowRanges()` as 1-bp `GRanges`.** Never move coordinates back into ordinary row-data columns. The class validity check rejects any range with width != 1.
2. **Align sites by `findOverlaps()` plus `mod_type`/`motif` checks**, never by row names or `site_key` strings. `site_key` is display-only.
3. **Stay modification-type agnostic.** No `if (mod_type == "6mA")` special cases. `modTypes(object)` returns what is present, not a fixed list.
4. **Analyze and correct by `mod_context`.** `diffMethyl()` loops per `mod_context`; multiple-testing correction is genome-wide across all contexts in a call.
5. **Effect sizes on the beta scale (0-1).** Even backends that fit on M-values transform back before reporting.
6. **Genome sizes from `Seqinfo`/`seqlengths()`**, never hardcoded organism values.
7. **`annotateSites()` keeps all associations as list-columns** (`CharacterList`, `IntegerList`, `NumericList`). Never collapse to a single closest feature.
8. **Use `siteCoverage(object)`** for the coverage assay; `coverage(commaData)` is a deprecated compatibility wrapper because `IRanges::coverage()` has a different Bioconductor meaning.

## Dependency discipline

- Do not add `tidyverse`. Prefer base R, Bioconductor APIs, or explicit narrow dependencies.
- Heavy statistical and annotation backends (`methylKit`, `limma`, `clusterProfiler`, `Rsamtools`, `rtracklayer`, `BSgenome`) are `Suggests`. Guard their use with `requireNamespace()` and call them with explicit `::`.
- Use explicit namespace calls where masking is known: `S4Vectors::DataFrame()`, `dplyr::rename()`, etc. Two verified-safe masking traps (`diag()` scalar trap, `rename()` masking) are documented in [pitfalls](background--pitfalls).
- Prefer base `vapply()`/`lapply()` over superseded purrr `map_dfr()`/`map_dbl()`.

## Roxygen and documentation

- Every exported function needs `@param`, `@return`, `@examples`, and `@export`.
- Examples that require user files, external annotation databases, internet, or heavy data use `\dontrun{}`, **not** `\donttest{}`. CI runs donttest examples, so a donttest example that needs a missing file will crash `R CMD check` (gotcha G-006).
- Keep examples small and based on `comma_example_data` where possible.
- Avoid non-ASCII characters in R source, roxygen, and examples (gotcha G-004).
- Never hand-edit generated `man/*.Rd`. Run `Rscript -e "devtools::document()"` after roxygen changes.

## Style and formatting

CI enforces the tidyverse style guide via `styler` and `lintr`: 2-space indentation and an 80-character line width. Run `Rscript -e "styler::style_pkg()"` before committing. The `.lintr` config excludes `renv`, `man`, and `docs`.

## Error tracking and logging

`R/logger.R` provides an opt-in structured logging and error-tracking layer used by the parsers and constructor. It is off by default. When enabled it records breadcrumbs and can forward captured errors to a reporter callback or to Sentry.

| Option / env var | Effect |
|---|---|
| `commaKit.error_tracking` / `COMMAKIT_ERROR_TRACKING` | Capture recent error events into `options("commaKit.error_tracking.events")` |
| `commaKit.error_tracking.reporter` | Receive event payloads in process |
| `commaKit.sentry.dsn` / `SENTRY_DSN` | Send captured errors to Sentry (needs the suggested `curl` package) |

The logger sanitizes context and redacts sensitive field names before sending (`.comma_sanitize_context()`, `.comma_redact_fields()`, `.comma_sensitive_field()`), so it never forwards secrets. See [configuration](reference--configuration) for the full option list.

## Where this is enforced

- Validity rules: `setValidity("commaData", ...)` in `R/commaData_class.R`.
- Style: `.lintr`, `.pre-commit-config.yaml`, and the `style.yaml` workflow.
- Contracts: the test suite in `tests/testthat/`, especially `test-commaData.R`, `test-annotateSites.R`, and `test-diffMethyl.R`. See [testing](how-to-contribute--testing).
