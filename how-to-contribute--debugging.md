# Debugging

This page collects the environment pitfalls and troubleshooting notes that trip
up commaKit development. Most are documented in the `dev/knowledge/known-issues.md`
card; this is a working summary.

## Environment

- **Use R 4.5 for CI parity.** CI is pinned to R 4.5 because the S4Vectors C API
  breaks in R 4.6.0 and Bioconductor has not patched it. Local development on
  R 4.6.0 may hit crashes that CI does not.
- **Suggested packages must be installed for full checks.** Examples, vignettes,
  and some tests use `Suggests` packages (`methylKit`, `limma`,
  `clusterProfiler`, `KEGGREST`, `Rsamtools`, `BSgenome`, and others). A full
  `devtools::check()` needs them plus `BiocCheck`.

## Structured logging and error tracking

`R/logger.R` provides opt-in structured logging and error tracking. Enable
JSON breadcrumbs during a debugging session:

```r
options(commaKit.log = TRUE)                 # or COMMAKIT_LOG=true
options(commaKit.error_tracking = TRUE)      # capture recent error events
getOption("commaKit.error_tracking.events")  # inspect captured events
```

Captured events can be routed to an in-process reporter
(`commaKit.error_tracking.reporter`) or to Sentry
(`commaKit.sentry.dsn` / `SENTRY_DSN`, requires the suggested `curl` package).
Log fields are redacted before emission. Logging is off by default, so it never
interferes with normal use.

## Common errors and fixes

| Symptom | Cause | Fix |
|---|---|---|
| `object of type 'closure' is not subsettable` in `diffMethyl(method = "methylkit")` | Sites with zero coverage in all samples reach `glm.fit` | Handled: `.runMethylKit()` drops zero-total-coverage sites and assigns `p = NA`. See [Statistical backends](features--differential-methylation--backends). |
| Constructor stops on a chromosome mismatch | Methylation file has a chromosome absent from `genome` | Provide genome sizes for every chromosome present in the data. |
| bedMethyl fields shifted into wrong columns | Input was not strictly tab-delimited | Use complete tab-separated modkit `pileup` output; the parser requires `sep = "\t"`. |
| Example in docs never runs | `\dontrun{}` used for user-file examples | Correct: CI runs `\donttest{}`, so external-file examples use `\dontrun{}` (gotcha G-006). |
| R CMD check encoding note | Non-ASCII character in docs/source | Replace with ASCII equivalents (avoid characters like the multiplication sign). |
| Unexpected `padj = 1` instead of `NA` | Untestable site (zero variance / zero coverage) | Expected: assigned `p = 1` or `NA` under the null, consistent across the family. |

## Verified-safe conventions

Two historical R traps are verified absent and should stay that way:

- No `diag(x)` with scalar `x` (would silently create an x-by-x identity matrix).
- All `rename()` calls use the explicit `dplyr::rename()` prefix to avoid masking
  by `S4Vectors::rename()`.

## Related

- [Testing](how-to-contribute--testing)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Design decisions](background--design-decisions)
- [Pitfalls](background--pitfalls)
