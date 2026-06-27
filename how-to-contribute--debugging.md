# Debugging

This page covers common errors, gotchas, and edge cases that trip up developers and users of commaKit. Most issues are documented behavior rather than confirmed bugs.

## Turning on structured logging

When a `commaData()` construction misbehaves, enable the opt-in observability layer to see per-sample progress as structured JSON:

```r
options(commaKit.log = TRUE)        # or Sys.setenv(COMMAKIT_LOG = "true")
cd <- commaData(files, colData, caller = "modkit")
```

This prints events such as `sample_parse_started`, `sample_parse_finished`, `expected_mod_contexts_sites_dropped`, and `commaData_construct_finished`. To capture the context of a parse failure, also set `options(commaKit.error_tracking = TRUE)` and inspect `getOption("commaKit.error_tracking.events")`. See [logging and error tracking](systems--logging) for all options.

## Common gotchas

### methylKit crashes on zero-coverage sites

**What happens:** `methylKit::calculateDiffMeth()` crashes when a site has zero coverage in all samples after filtering.

**Fix:** commaKit wraps this and assigns `p = 1` (consistent with the null hypothesis). A regression test exists in `tests/testthat/test-diffMethyl.R`.

**User impact:** Should not crash anymore, but may be surprising that such sites get `padj = 1` instead of `NA`.

### CI pinned to R 4.5

**Why:** S4Vectors C API breaks in R 4.6.0. Bioconductor has not patched yet.

**Impact:** None for users. Developers must use R 4.5 for CI. The `renv.lock` pins R 4.5.3.

### Non-ASCII characters cause R CMD check notes

**What:** Characters like the multiplication sign in documentation cause encoding notes.

**Fix:** Replaced with ASCII equivalents (e.g., `x`).

**Impact:** None. Cosmetic only. Avoid non-ASCII in R source, roxygen, and examples.

### `\donttest{}` vs `\dontrun{}` in examples

**What:** CI runs `--run-donttest`, so `\donttest{}` examples execute during R CMD check. Four roxygen examples used `\donttest{}` but referenced files not included in the package, causing crashes.

**Fix:** Changed `\donttest{}` to `\dontrun{}` for examples that need user-provided files, external annotation databases, internet, or heavy data.

**Rule:** Use `\dontrun{}` for examples requiring external resources. Use `\donttest{}` only for examples that can run with bundled data but are slow.

### `org.EcK12.eg.db` requires `::` syntax in examples

**What:** Cannot use `library(org.EcK12.eg.db)` in examples. Must use `org.EcK12.eg.db::org.EcK12.eg.db`.

**Why:** R CMD check does not attach suggested packages during example evaluation.

### `coverage()` vs `siteCoverage()`

**What:** `coverage(commaData)` is a deprecated compatibility wrapper because `IRanges::coverage()` has a different Bioconductor meaning.

**Fix:** Use `siteCoverage(object)` in all new code and documentation.

### `diag()` scalar trap

**What:** If `diag(x)` appears with scalar `x`, it creates an x-by-x identity matrix instead of a 1-by-1 matrix. Silent bug.

**Status:** Verified safe. No `diag()` usage in the codebase. Documented as a convention gotcha for future contributors.

### `S4Vectors::rename()` vs `dplyr::rename()` masking

**What:** If the code uses `rename()` without `dplyr::` prefix, it may call `S4Vectors::rename()` which has different semantics.

**Status:** Verified safe. All `rename()` calls use the `dplyr::rename()` prefix explicitly.

## Edge cases (tested but worth knowing)

### Zero-variance sites in `diffMethyl()`

Sites with identical methylation across all samples get `padj = 1` or `NA` depending on backend. Edge case tests exist.

### Perfect separation in `diffMethyl()`

Sites where one group is all 0 and the other is all 1. Handled by the methylKit wrapper. Edge case tests exist.

### Single-condition sites

Sites that only appear in one condition (all samples in the other condition have `NA`). Edge case tests exist.

### Circular chromosome wrap in `slidingWindow()`

Positions near chromosome boundaries wrap around when `circular = TRUE`. Boundary behavior has known-value tests.

## Validation commands for debugging

```bash
# Run a specific test file to reproduce an issue
Rscript -e "testthat::test_file('tests/testthat/test-diffMethyl.R')"

# Run filtered tests
Rscript -e "devtools::test(filter = 'diffMethyl')"

# Full check to reproduce CI failures
Rscript -e "devtools::check(build_args = c('--no-build-vignettes'))"

# Full check including vignettes
Rscript -e "devtools::check()"
```

## Where to look for known issues

| Source | Content |
|---|---|
| `dev/knowledge/known-issues.md` | Confirmed bugs, potential bugs, gotchas, edge cases, missing tests |
| `dev/knowledge/test-quality.md` | Historical test audit with improvement themes |
| `tests/testthat/test-integration.R` | End-to-end pipeline test |

## See also

- [Testing](how-to-contribute--testing) -- test framework and conventions
- [Tooling](how-to-contribute--tooling) -- CI and build system
- [Logging and error tracking](systems--logging) -- structured logs and error capture
- [Pitfalls and danger zones](background--pitfalls) -- full known issues catalog
