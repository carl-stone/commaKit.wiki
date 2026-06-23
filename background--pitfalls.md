# Pitfalls and danger zones

This page catalogs known issues, gotchas, and edge cases in commaKit. Most are documented behavior rather than confirmed bugs. The source of truth is `dev/knowledge/known-issues.md`.

## Confirmed bugs

None confirmed at this time. All known issues are potential, documented behavior, or edge cases.

## Known gotchas

### methylKit crashes on zero-coverage sites

`methylKit::calculateDiffMeth()` crashes when a site has zero coverage in all samples after filtering. commaKit wraps this and assigns `p = 1` (consistent with the null hypothesis). A regression test exists in `tests/testthat/test-diffMethyl.R`. Users may be surprised that such sites get `padj = 1` instead of `NA`.

### CI pinned to R 4.5

S4Vectors C API breaks in R 4.6.0. Bioconductor has not patched yet. Developers must use R 4.5 for CI. No impact on users. The `renv.lock` pins R 4.5.3.

### Non-ASCII characters cause R CMD check notes

Characters like the multiplication sign in documentation cause encoding notes. Use ASCII equivalents (e.g., `x`). Avoid non-ASCII in R source, roxygen, and examples.

### `\donttest{}` examples that reference external files

CI runs `--run-donttest`, so `\donttest{}` examples execute during R CMD check. Four roxygen examples used `\donttest{}` but referenced files not included in the package, causing crashes. The fix was to change `\donttest{}` to `\dontrun{}` for all four. Use `\dontrun{}` for examples that need user-provided files, external annotation databases, internet, or heavy data.

### `org.EcK12.eg.db` requires `::` syntax in examples

Cannot use `library(org.EcK12.eg.db)` in examples. Must use `org.EcK12.eg.db::org.EcK12.eg.db` because R CMD check does not attach suggested packages during example evaluation.

### `mod_type` parameter type varied by function (resolved)

Older docs recorded that some functions accepted a character vector while others accepted only a single string. The main exported filtering surfaces now document `mod_type` as a character vector or `NULL`, routed through shared site-filter helpers. `parse_megalodon()` remains a parser-specific exception because legacy Megalodon input cannot infer the modification type.

### `gene_role` default uses match-arg pattern

The default is `gene_role = c("target", "regulator", "both")` with `match.arg()`. This is R idiom for restricting to specific values. Slightly different from a typical "default = 'target'" pattern but not an actual issue.

## Potential bugs (verified safe)

### `diag()` scalar trap

If `diag(x)` appears in source with scalar `x`, it creates an x-by-x identity matrix instead of a 1-by-1 matrix. Verified safe: no `diag()` usage in the codebase. Documented as a convention gotcha for future contributors.

### `S4Vectors::rename()` vs `dplyr::rename()` masking

If the code uses `rename()` without `dplyr::` prefix, it may call `S4Vectors::rename()` which has different semantics. Verified safe: all `rename()` calls use the `dplyr::rename()` prefix explicitly.

## Edge cases (tested but worth knowing)

### Zero-variance sites in `diffMethyl()`

Sites with identical methylation across all samples get `padj = 1` or `NA` depending on backend. Edge case tests exist.

### Perfect separation in `diffMethyl()`

Sites where one group is all 0 and the other is all 1. Handled by the methylKit wrapper. Edge case tests exist.

### Single-condition sites

Sites that only appear in one condition (all samples in the other condition have `NA`). Edge case tests exist.

### Circular chromosome wrap in `slidingWindow()`

Positions near chromosome boundaries wrap around when `circular = TRUE`. Boundary behavior has known-value tests for circular wrap-around.

## Missing test coverage

### Full-pipeline integration (covered)

`tests/testthat/test-integration.R` now exercises the end-to-end workflow: `commaData()` -> `annotateSites()` -> `diffMethyl()` -> `results()` -> `filterResults()` -> `enrichMethylation()`. Keep strengthening this file when result-layer or enrichment contracts change.

### Real-world parser edge cases (partially covered)

Tests cover blank-field rejection, space-separated file rejection, count-based beta, zero-coverage drops, and Dorado CIGAR/MM/ML edge cases. Remaining gaps: no tests with real production files, unexpected chromosome names, large-file performance, and Megalodon edge cases beyond basic valid/invalid input.

### Performance at scale

No tests for memory or runtime with 50K+ sites. Package may not scale to real bacterial genomes. Not tested.

## Key source files

| File | Purpose |
|---|---|
| `dev/knowledge/known-issues.md` | Full known issues catalog |
| `tests/testthat/test-diffMethyl.R` | DM edge case and zero-coverage tests |
| `tests/testthat/test-integration.R` | End-to-end pipeline test |
| `tests/testthat/test-slidingWindow.R` | Circular boundary tests |

## See also

- [Debugging](how-to-contribute--debugging) -- practical debugging guide
- [Testing](how-to-contribute--testing) -- test framework and gaps
- [Design decisions](background--design-decisions) -- rationale for design choices
