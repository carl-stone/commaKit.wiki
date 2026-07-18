# Testing

commaKit uses testthat (edition 3) with `devtools::test()`. Tests emphasize
behavior contracts over snapshots: they check object classes, assay values,
per-`mod_context` semantics, and edge cases rather than pixel-level plot
output.

## Running tests

```bash
Rscript -e "devtools::test()"                                       # whole suite
Rscript -e "devtools::test(filter = 'diffMethyl')"                  # by area
Rscript -e "testthat::test_file('tests/testthat/test-annotateSites.R')"  # one file
Rscript dev/test-timing.R                                           # per-file timing
```

Record the exact command and result in the PR body or worker report.

## Layout

Tests live in `tests/testthat/` and mirror source function names: `R/diffMethyl.R`
pairs with `tests/testthat/test-diffMethyl.R`. Shared fixtures belong in
`tests/testthat/helper-commaData-fixtures.R` and should be reused before
creating ad hoc data. Each test file must be runnable on its own with no hidden
dependence on order.

The suite currently spans about 40 test files covering the constructor,
accessors, parsers, annotation, differential methylation and its backends,
enrichment, QC/regional functions, all eight plots, assay/result layers,
DelayedArray behavior, an end-to-end integration test
(`tests/testthat/test-integration.R`), project metadata, readiness checks, and
vignette rendering.

## What to assert

- Object shape: for `commaData`, assert assays, `rowRanges()`, `sampleInfo()`,
  `siteInfo()`, `modTypes()`, `modContexts()`, `assayLayers()`, and
  `resultLayers()` as relevant.
- Differential methylation: verify per-`mod_context` grouping, beta-scale effect
  sizes, adjusted p-values, and clear behavior on insufficient data.
- Plots: assert the returned class, required aesthetics/data, and filtering
  behavior. Avoid fragile visual snapshots.
- Warnings and errors: match stable message fragments, not whole strings.

## Common traps

- Do not assume row order is biologically meaningful unless the function
  guarantees it.
- Do not compare floating-point values with exact equality; use tolerance.
- Keep fixtures deterministic and small. The bundled example data
  (`comma_example_data`) is generated with seed `1312` and is a reliable base.
- Tests that need generated docs or external files should explain why and stay
  out of the fast path.

## Edge cases that must stay covered

The test suite encodes the tricky behaviors documented in
[Debugging](how-to-contribute--debugging) and the known-issues card: zero-variance sites,
perfect separation, single-condition sites, zero-coverage sites in the methylKit
backend, circular chromosome wrap in `slidingWindow()`, and the annotation
list-column types. Strengthen these when touching nearby code.

## Related

- [Development workflow](how-to-contribute--development-workflow)
- [Tooling](how-to-contribute--tooling) - CI runs coverage, stability, and timing workflows.
- [Debugging](how-to-contribute--debugging)
