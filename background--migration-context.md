# Migration context

Active contributors: Carl Stone

This page explains two structural changes that shaped the current package: the Schema v2 data-model migration and the rename from `comma` to `commaKit`. Both are recorded in `NEWS.md` and in design decisions D-007 and D-011 through D-014 in `dev/knowledge/design-decisions.md`. The wider naming and project history lives in [lore](lore).

## The Schema v2 data-model migration

Schema v2 reworked how a `commaData` object stores genomic sites and analysis metadata. It is the reason older objects must be rebuilt rather than loaded.

- **Positions moved into `rowRanges()`.** Genomic coordinates are now 1-bp `GRanges` in `rowRanges()`, and the class migrated from `SummarizedExperiment` to `RangedSummarizedExperiment` (D-007, PR #100). This enables native `findOverlaps()`-based alignment and matches Bioconductor conventions. See [commaData](primitives--commadata).
- **`mod_context` derived on demand.** Instead of a stored `rowData` column, `mod_context` is computed from `mod_type` and `motif` by `modContexts()` and `siteInfo()` (D-011). When `motif` is `NA` (Dorado or Megalodon callers), the fallback is the `mod_type` string alone, never `"6mA_NA"`. See [Sites and mod_context](primitives--sites-and-mod-context).
- **Caller and minimum coverage moved to `metadata()`.** Caller identity and the `min_coverage` setting are stored in `metadata(object)` rather than as per-site columns.
- **`expected_mod_contexts` constructor parameter.** `commaData()` accepts `expected_mod_contexts`, a named list mapping mod types to allowed motifs (for example `list("6mA" = c("GATC", "ACCACC"), "5mC" = "CCWGG")`). Sites with unexpected `mod_type` x `motif` combinations are dropped at construction with an informative per-type message.
- **`filterSites()` replaces `subset.commaData()`.** `filterSites()` is the preferred high-level site and sample filter and gains a `mod_context` parameter. `subset.commaData()` remains as deprecated compatibility and forwards to `filterSites()`.
- **`siteCoverage()` replaces `coverage()`.** `siteCoverage()` is the preferred coverage-matrix accessor. `coverage(commaData)` remains as deprecated compatibility because `coverage()` already has an established Bioconductor meaning.

### Objects must be recreated

The Schema v2 model moved positions into `rowRanges()`, stores `mod_type`/`motif` as row-range metadata, derives `mod_context` on demand, and keeps caller and minimum-coverage settings in `metadata(object)`. Objects created with earlier informal versions are not forward-compatible and should be recreated from source files using the updated constructor. This is the breaking change recorded in the 0.2.0 entry of `NEWS.md`.

## The comma to commaKit rename

The package identity changed from `comma` to `commaKit`. Repository, documentation, and installation URLs now use `carl-stone/commaKit`.

- **What changed:** the technical package name and all of its URLs.
- **What was kept for API continuity:** the exported `commaData` class name and the `comma_example_data` dataset name. Existing code that references those identifiers continues to work.

The earlier version numbers in `NEWS.md` (such as `comma 0.6.0` and `CoMMA 0.1.0`) are informal labels from the script-to-package transition and predate the 0.2.0 Schema v2 reset. They are retained for provenance and do not drive current metadata or release planning.

## Related pages

- [Design decisions](background--design-decisions)
- [commaData](primitives--commadata)
- [Sites and mod_context](primitives--sites-and-mod-context)
- [lore](lore)
