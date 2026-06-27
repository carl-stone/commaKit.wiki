# Debugging

This page collects errors and traps that recur in commaKit work, with the fix or workaround for each. For the broader catalog of gotchas, see [pitfalls](background--pitfalls); for the conventions that prevent many of them, see [patterns and conventions](how-to-contribute--patterns-and-conventions).

## S4 validity failures

The `commaData` validity check (`setValidity("commaData", ...)` in `R/commaData_class.R`) is strict, so most construction errors surface there. Common causes:

- **Range width is not 1.** Every genomic site must be a 1-bp range in `rowRanges()`. A range with width != 1 is rejected. Do not move coordinates into ordinary row-data columns.
- **`mod_type` factor levels.** `mod_type` must be a factor with consistent levels. A stray or unexpected level fails validity.
- **Beta out of range.** Methylation beta values must lie in `[0, 1]`. Values outside this range, including from a miscomputed `Nmod / Nvalid_cov`, fail validity.
- **Counts exceeding coverage.** Count assays (`mod_counts`, `canonical_counts`, `other_mod_counts`) must not exceed `coverage` at any site.

When debugging, call `validObject(object)` directly to get the specific failing rule.

## methylKit zero-coverage crash

`diffMethyl()` with the methylKit backend previously crashed on sites that had zero coverage in one or more samples. This is fixed: such sites are now handled and assigned a p-value of 1 rather than aborting the run. If you see a regression here, check that zero-coverage handling survives backend changes.

## The `\donttest{}` versus `\dontrun{}` example trap

CI runs `\donttest{}` examples during `R CMD check`. An example that needs a missing file, an external annotation database, the internet, or heavy data must be wrapped in `\dontrun{}`, not `\donttest{}`. A `\donttest{}` example that depends on something unavailable in CI will crash the check. Keep examples small and based on `comma_example_data` where possible.

## Non-ASCII R CMD check notes

Non-ASCII characters in R source, roxygen comments, or examples raise `R CMD check` notes. Keep all R sources ASCII. This applies to documentation prose embedded in roxygen as well.

## R 4.6.0 S4Vectors break

R 4.6.0 introduced an S4Vectors incompatibility that breaks the package. CI pins R 4.5 (Bioconductor 3.22) to avoid it. Develop and validate against R 4.5; use `dev/run-r-4.5.sh` or the devcontainer to match CI (see [tooling](how-to-contribute--tooling)).

## `org.EcK12.eg.db` requires `::` syntax

Examples and code that use the `org.EcK12.eg.db` annotation database must reference it with explicit `::` syntax. Calling it without the namespace qualifier fails because it is a suggested dependency that is not attached. Guard suggested-package use with `requireNamespace()` and call through `::`.

## Opt-in error tracking and logging

`R/logger.R` provides an opt-in structured logging and error-tracking layer used by the parsers and constructor. It is off by default. Turn it on to capture breadcrumbs while reproducing a failure:

```r
options(commaKit.error_tracking = TRUE)
```

Captured error events land in `options("commaKit.error_tracking.events")`. You can also register an in-process reporter via `commaKit.error_tracking.reporter`. The logger sanitizes context and redacts sensitive field names before forwarding anything, so it does not leak secrets. See [patterns and conventions](how-to-contribute--patterns-and-conventions) for the full option table.
