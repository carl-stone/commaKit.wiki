# Pitfalls

Known gotchas, edge cases, and verified-safe conventions distilled from
`dev/knowledge/known-issues.md`. These are documented behavior that trips up
users or contributors. For troubleshooting steps, see
[Debugging](how-to-contribute--debugging).

## Known gotchas

### G-001: methylKit crashes on zero-coverage sites

`methylKit::calculateDiffMeth()` crashes when a site has zero coverage in all
samples after filtering. commaKit wraps this: `.runMethylKit()` drops
zero-total-coverage sites and assigns `p = NA`. Such sites get `padj = 1` or
`NA` instead of crashing. See
[Statistical backends](features--differential-methylation--backends).

### G-002: CI pinned to R 4.5

S4Vectors C API breaks in R 4.6.0 and Bioconductor had not patched it at the
time. CI is pinned to R 4.5. No user impact; developers must use R 4.5 for CI
parity.

### G-003: org.EcK12.eg.db requires `::` syntax in examples

`library(org.EcK12.eg.db)` does not work in roxygen examples because R CMD
check does not attach suggested packages during example evaluation. Use
`org.EcK12.eg.db::org.EcK12.eg.db` instead.

### G-004: Non-ASCII characters cause R CMD check notes

Characters like the multiplication sign in documentation cause encoding notes.
Replace with ASCII equivalents.

### G-006: donttest examples that reference external files

`\donttest{}` is not safe for examples that need external files because CI
runs `--run-donttest`. Use `\dontrun{}` for examples requiring user-provided
files, external databases, internet, or heavy data.

### G-007: gene_role default uses match-arg pattern

The `gene_role` default is `c("target", "regulator", "both")` with
`match.arg()`, which defaults to the first element (`"target"`). This is
standard R idiom but slightly unusual compared to an explicit
`default = "target"`.

## Resolved or stale

### G-005: mod_type parameter type varied by function (resolved)

Older docs recorded that some functions accepted a character vector while
others accepted only a single string. The main exported filtering surfaces now
document `mod_type` as a character vector or `NULL`, routed through shared
site-filter helpers. `parse_megalodon()` remains a parser-specific exception
because legacy Megalodon input cannot infer the modification type.

## Verified-safe conventions

Two historical R traps are verified absent and should stay that way:

### P-001: diag() scalar trap (verified safe)

`diag(x)` with scalar `x` creates an x-by-x identity matrix instead of a 1x1
matrix. Verified: no `diag()` usage in `R/*.R`. Documented as a convention
gotcha for future contributors.

### P-002: S4Vectors::rename() vs dplyr::rename() masking (verified safe)

All `rename()` calls use the explicit `dplyr::rename()` prefix to avoid
calling `S4Vectors::rename()`, which has different semantics. Verified safe.

## Edge cases (tested but worth knowing)

| Case | Behavior |
|---|---|
| Zero-variance sites in `diffMethyl()` | `padj = 1` or `NA` depending on backend |
| Perfect separation (one group all 0, other all 1) | Handled by methylKit wrapper |
| Single-condition sites (only one condition has data) | `NA` results, tested |
| Circular chromosome wrap in `slidingWindow()` | Positions wrap when `circular = TRUE`, known-value tests exist |

## Missing test coverage

- **Real-world parser edge cases** (M-002): No tests with real production
  modkit or Dorado files beyond the bundled synthetic fixture. No large-file
  performance tests.
- **Performance at scale** (M-003): No tests for memory/runtime with 50K+
  sites. The package may not scale to real bacterial genomes without testing.
- **End-to-end integration** (M-001): Covered by `test-integration.R`, but
  real biological data remain out of scope for the synthetic fixture.

## Related

- [Design decisions](background--design-decisions)
- [Debugging](how-to-contribute--debugging)
- [Testing](how-to-contribute--testing)
