# Pitfalls and danger zones

Active contributors: Carl Stone

This page collects the bugs, gotchas, edge cases, and known limitations recorded in `dev/knowledge/known-issues.md`. Read it before debugging surprising behavior or before changing a function that touches one of the areas below. The knowledge file remains the source of truth and is updated when an issue is reproduced or resolved.

## Confirmed bugs

None confirmed at this time. All current known issues are potential, documented behavior, or edge cases.

## Verified-safe potential bugs

These are masking traps that have been checked and found absent. They are kept as conventions so future contributors do not reintroduce them.

| ID | Trap | Status |
|---|---|---|
| P-001 | `diag(x)` with a scalar `x` builds an `x` by `x` identity matrix instead of a 1x1 matrix, a silent bug. | Verified safe (2026-05-30). No `diag()` usage in the codebase. |
| P-002 | `rename()` without a prefix may call `S4Vectors::rename()` with different semantics than `dplyr::rename()`. | Verified safe (2026-05-30). All `rename()` calls use the `dplyr::` prefix. |

## Known gotchas

Documented behavior that can surprise users or developers.

- **G-001: methylKit and zero-coverage sites.** `methylKit::calculateDiffMeth()` crashes when a site has zero coverage in all samples after filtering. commaKit wraps this, filters such sites, and assigns `p = 1` (consistent with the null hypothesis), so those sites get `padj = 1` rather than `NA`. A regression test lives in `test-diffMethyl.R`.
- **G-002: CI pinned to R 4.5.** The S4Vectors C API breaks on R 4.6.0 and Bioconductor has not patched it yet. This affects developers (CI must run R 4.5), not users.
- **G-003: `org.EcK12.eg.db` needs `::` syntax.** Examples cannot use `library(org.EcK12.eg.db)` and must use `org.EcK12.eg.db::org.EcK12.eg.db`, because R CMD check does not attach suggested packages during example evaluation.
- **G-004: Non-ASCII characters cause check notes.** Characters like the multiplication sign in documentation trigger encoding notes, so they are replaced with ASCII equivalents (for example `x`). Cosmetic only.
- **G-005: `mod_type` parameter type (resolved/stale).** Older docs noted that some functions took a vector and others a single string. The main filtering surfaces now document `mod_type` as a character vector or `NULL` through shared site-filter helpers. `parse_megalodon()` stays a parser-specific exception because legacy Megalodon input cannot infer the modification type. Do not copy the old inconsistency into new docs.
- **G-006: `\donttest{}` versus `\dontrun{}` trap.** CI runs `--run-donttest`, so `\donttest{}` examples execute. Four examples (`commaData()`, `loadAnnotation()`, `findMotifSites()`) referenced files not in the package and crashed R CMD check; they were changed to `\dontrun{}`. Use `\dontrun{}` for examples that need user-provided files.
- **G-007: `gene_role` uses match-arg.** The default is `gene_role = c("target", "regulator", "both")` with `match.arg()`. This is a valid R idiom but differs from the more common single-value default.

## Edge cases

These are tested but worth knowing when interpreting results.

| ID | Situation | Behavior |
|---|---|---|
| E-001 | Zero-variance sites in `diffMethyl()` (identical methylation across all samples). | Get `padj = 1` or `NA` depending on backend. Tested. |
| E-002 | Perfect separation (one group all 0, the other all 1). | Handled by the methylKit wrapper. Tested. |
| E-003 | Single-condition sites (the other condition is all `NA`). | Handled with edge case tests. |
| E-004 | Circular chromosome wrap in `slidingWindow()` when `circular = TRUE`. | Positions near boundaries wrap around. Verified with known-value tests; high confidence for bacterial-genome use. |

## Known limitations and missing tests

- **M-001: Full-pipeline integration (now covered).** `tests/testthat/test-integration.R` exercises `commaData()` through `annotateSites()`, `diffMethyl()`, `results()`, `filterResults()`, and `enrichMethylation()`. Real biological data remain out of scope for the synthetic fixture.
- **M-002: Real-data parser fixtures (partially covered).** The modkit parser now uses an explicit tab delimiter, computes beta from authoritative count fields (`Nmod / Nvalid_cov`), and drops zero-valid-coverage rows. Tests cover blank-field rejection, space-separated file rejection, count-based beta, zero-coverage drops, and Dorado CIGAR/MM/ML edge cases. Remaining gaps: no real production modkit or Dorado files beyond the synthetic fixture, no exotic chromosome-name coverage at the parser level, no very large file performance tests, and Megalodon edge cases beyond basic valid/invalid input.
- **M-003: Performance at scale (untested).** There are no memory or runtime tests with 50K+ sites, so scaling to real bacterial genomes is unverified.

## Related pages

- [Design decisions](background--design-decisions)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Differential methylation](features--differential-methylation)
