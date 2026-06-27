# Lore

This page narrates how commaKit reached its current state. The timeline is drawn from `NEWS.md`, which preserves both the current version history and the historical pre-reset changelog. Each era below is anchored to a date or version. Where the reasoning behind a change is not documented, the text flags it as an inference rather than a fact.

For the data-model migration that underlies the current baseline, see [migration context](background--migration-context). For where the package sits today, see the [overview](overview).

## Eras

### CoMMA: the initial release (v0.1.0)

The package began as **CoMMA**, short for "Comparison of Microbial Methylated Adenines." This first release was narrow in scope: three exported functions (`annotateMethylSites()`, `annotateTSS()`, and `methylRollingMedian()`) and nine bundled `.rda` datasets specific to *E. coli* K-12 MG1655. The early focus was adenine methylation in one organism, which the name reflects.

### Rename to comma (v0.2.0, historical label)

The package was renamed to **comma** ("Comparative Methylomics for Microbial Analysis"), broadening the scope from adenine methylation alone to all modification types (6mA, 5mC, 4mC). This era introduced the foundations that still define the package:

- the `commaData` S4 class, then extending `SummarizedExperiment`;
- the `commaData()` constructor;
- the modkit and Megalodon parsers, plus a Dorado parser stub that returned a clear "not yet implemented" error;
- supporting functions `findMotifSites()`, `loadAnnotation()`, and a set of accessors.

The nine MG1655-specific datasets were removed because they were tied to one organism, and a synthetic `comma_example_data` object took their place. The minimum R version moved to 4.1.0 and `biocViews` were added in anticipation of Bioconductor.

### Vectorized analysis (v0.3.0, historical label)

This era replaced the early looped analysis code with vectorized, `commaData`-aware functions. `annotateSites()` superseded the three earlier annotators and used `GenomicRanges::findOverlaps()` instead of nested loops. `slidingWindow()` replaced `methylRollingMedian()` and `methylRollingMean()` and read genome size from the object rather than a hardcoded value. New summary and coverage functions (`methylomeSummary()`, `coverageDepth()`, `varianceByDepth()`) arrived, and `writeBED()` was rewritten to remove hardcoded developer paths. The legacy functions were removed outright. `GenomeInfoDb` was promoted to an explicit import.

### Differential methylation and full Dorado support (v0.4.0 and v0.5.0, historical labels)

The differential-methylation core landed in the v0.4.0 era: `diffMethyl()` with a base-R quasibinomial backend and an optional methylKit backend, plus `results()` and `filterResults()` for extracting and filtering the output. The Dorado stub became a full BAM parser that reads MM/ML modification tags. The v0.5.0 era added the visualization layer (the eight `plot_*()` functions) and the first two vignettes required for Bioconductor.

### Bioconductor preparation (v0.6.0, historical label)

This era focused on submission readiness: `mValues()` for variance-stabilized M-values, M-value-based PCA in `plot_pca()`, and full roxygen2 documentation with examples throughout. The version was bumped to 0.6.0 specifically for Bioconductor submission preparation.

### Schema v2 and the commaKit rename (v0.2.0, current baseline)

The current baseline is a deliberate reset. The Schema v2 data model restructured the central object: genomic positions moved into `rowRanges()`, the class migrated from `SummarizedExperiment` to `RangedSummarizedExperiment`, `mod_context` became a value derived on demand from `mod_type` and `motif` rather than a stored column, and caller and minimum-coverage metadata moved into `metadata()`. Alongside the data model came `expected_mod_contexts` filtering at construction time, per-`mod_context` looping in `diffMethyl()`, named result layers, layered assays, and the `filterSites()` and `siteCoverage()` accessors. The package namespace was renamed from `comma` to `commaKit` ("Comparative Microbial Methylomics Analysis Kit"). The roadmap records Schema v2 as merged to `main` on 2026-05-21.

The version number was reset at this point: the informal historical labels had reached 0.6.0, and the Schema v2 baseline was deliberately renumbered to 0.2.0. The roadmap's versioning policy reserves 0.99.0 for the actual Bioconductor submission, which appears to be why the maintainer chose to renumber downward rather than continue from 0.6.0, though the exact rationale is not spelled out.

## Longest-standing concepts

- **The `commaData` object.** Introduced in the comma era and still the single container through which every analysis flows. Its internals changed substantially at Schema v2, but the class name and its role have persisted.
- **The synthetic example dataset.** `comma_example_data` replaced the organism-specific `.rda` files and remains the canonical fixture for vignettes and tests. It is generated deterministically with seed 1312 in `data-raw/create_example_data.R`. Both the class and the dataset kept their original `comma`-era names through the commaKit rename, for API continuity.

## Deprecated and removed features

| Old | Replacement | Status |
|---|---|---|
| `annotateMethylSites()`, `annotateTSS()`, `annotateTTS()` | `annotateSites()` | removed |
| `methylRollingMedian()`, `methylRollingMean()` | `slidingWindow()` | removed |
| `calculateMethylSiteDepth()`, `varByCoverage()` | `coverageDepth()`, `varianceByDepth()` | removed (were unexported) |
| `coverage(commaData)` | `siteCoverage()` | deprecated compatibility wrapper |
| `subset.commaData()` | `filterSites()` | deprecated compatibility wrapper |
| `ComplexHeatmap`, `ggrepel` suggests | `ggplot2` (with optional `patchwork`) | removed from `Suggests` |

The two surviving wrappers (`coverage()` and `subset.commaData()`) were kept as deprecated shims because their preferred replacements were introduced for naming-conflict reasons rather than to break existing scripts outright.

## Major rewrites

The Schema v2 data model is the largest rewrite in the package's history. It changed the storage layout of the central object, the alignment strategy (no rownames; `findOverlaps()`-based), and the way modification context is represented. Earlier rewrites, such as the move from looped annotators to `annotateSites()`, were significant but narrower in scope.

## Forward roadmap

The roadmap points the package along a deliberate sequence:

- **0.2.x**: test quality. The current focus is replacing smoke tests with discriminating, known-value tests.
- **0.99.0**: Bioconductor submission, the version reserved specifically for that purpose.
- **1.0.0**: a stable release, explicitly not to be claimed before stability is earned.

Beyond 1.0, the roadmap lists aspirational features (effect-size shrinkage, DMR calling, complex designs, QC reporting, and variance-stabilizing transformations) that are described as future ideas rather than commitments.
