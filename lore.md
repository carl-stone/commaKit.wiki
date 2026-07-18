# Lore

The story of how commaKit evolved. Git history reaches back to the first commit on 2022-06-13, went largely dormant through 2023-2025, and saw its main development burst between March and July 2026 (see the activity trend in [By the numbers](by-the-numbers)). Because the pre-reset versions predate the current package identity, this timeline still leans on `NEWS.md`, the `dev/knowledge/` bundle, and design-decision records for the version narrative. `NEWS.md` labels the pre-reset versions explicitly as informal historical labels; they mark logical phases, not precisely dated calendar releases.

## Eras

### The CoMMA era (v0.1.0)

The project began as **CoMMA** (Comparison of Microbial Methylated Adenines), a narrowly scoped package focused on adenine (6mA) methylation. It exported three functions (`annotateMethylSites()`, `annotateTSS()`, `methylRollingMedian()`) and shipped nine *E. coli* K-12 MG1655-specific `.rda` datasets. The code relied on nested for-loops and hardcoded genome sizes.

### The comma rename and the SummarizedExperiment turn (v0.2.0 historical)

The package was renamed **comma** (Comparative Methylomics for Microbial Analysis) to reflect a broader scope: all modification types (6mA, 5mC, 4mC), not just adenine. This era introduced the `commaData` S4 class extending `SummarizedExperiment`, the `commaData()` constructor, the modkit and Megalodon parsers, `findMotifSites()`, `loadAnnotation()`, and the first accessors. The nine organism-specific datasets were removed in favor of a single synthetic `comma_example_data`. The minimum R version rose to 4.1.0 and `biocViews` was added for eventual Bioconductor submission.

### The vectorized-analysis rewrite (v0.3.0 historical)

A cluster of rewrites replaced the loop-based, hardcoded functions with vectorized, genome-agnostic equivalents. `annotateSites()` replaced three separate annotation functions with a single `findOverlaps()`-based function and the list-column model. `slidingWindow()` replaced the rolling-median/mean functions and always read genome size from `genome(object)`. `methylomeSummary()`, `coverageDepth()`, `varianceByDepth()`, and a rewritten `writeBED()` arrived. Root-level clutter and a historical analysis script were cleaned out.

### Differential methylation and the Dorado parser (v0.4.0 historical)

`diffMethyl()`, `results()`, and `filterResults()` established the core statistical workflow, with a base-R beta-binomial GLM backend and an optional methylKit backend. The Dorado BAM parser (MM/ML tags, CIGAR decoding) replaced its earlier stub. `methylKit` joined `Suggests`.

### Visualization and vignettes (v0.5.0 historical)

Seven plotting functions landed (`plot_methylation_distribution`, `plot_genome_track`, `plot_metagene`, `plot_volcano`, `plot_heatmap`, `plot_pca`, `plot_coverage`), all ggplot-based. Two Bioconductor-oriented vignettes and package-level documentation were added.

### Bioconductor preparation (v0.6.0 historical)

`mValues()` introduced the variance-stabilized M-value transform, and `plot_pca()` began using it internally. The version was bumped for Bioconductor submission preparation, with full roxygen documentation and a clean `R CMD check`.

### The Schema v2 reset and commaKit rename (v0.2.0 current, ~mid 2026)

The current baseline is a deliberate reset. The data model migrated from `SummarizedExperiment` to `RangedSummarizedExperiment` (D-007, PR #100): genomic positions moved into `rowRanges()` as 1-bp `GRanges`, `mod_type`/`motif` became row-range metadata, and `mod_context` became a derived-on-demand value (D-011, issue #95). Alignment moved to `findOverlaps()` with no row-name keys (D-012, PRs #117 and #105). Layered assays (D-013) and named differential-methylation result layers (D-014) were added, along with the backend-independent `dm_padj` contract (D-015). The technical package identity changed from `comma` to `commaKit` (Comparative Microbial Methylomics Analysis Kit), moving to `carl-stone/commaKit`, while the `commaData` class and `comma_example_data` dataset kept their names for API continuity. The design-decision and knowledge cards for this era carry timestamps from 2026-06-15 to 2026-07-05.

## Longest-standing concepts

- **The `commaData` object** has been the center of gravity since the comma rename, surviving the migration from `SummarizedExperiment` to `RangedSummarizedExperiment` while keeping its class name.
- **`comma_example_data`** (synthetic, deterministic) has been the example and test fixture since the organism-specific datasets were removed, and kept its name through the commaKit rename.
- **Modification-type-agnostic design** (D-008) has been a guiding principle since the CoMMA-to-comma broadening.

## Deprecated and replaced features

| Feature | Introduced | Replaced by | Notes |
|---|---|---|---|
| `annotateMethylSites()`, `annotateTSS()`, `annotateTTS()` | CoMMA / comma | `annotateSites()` (v0.3.0) | Removed nested for-loops. |
| `methylRollingMedian()`, `methylRollingMean()` | CoMMA / comma | `slidingWindow()` (v0.3.0) | Removed hardcoded genome size. |
| `calculateMethylSiteDepth()`, `varByCoverage()` | comma | `coverageDepth()`, `varianceByDepth()` (v0.3.0) | Never exported. |
| 9 MG1655-specific `.rda` datasets | CoMMA | `comma_example_data` (v0.2.0 historical) | Organism-specific, not reusable. |
| `subset.commaData()` | comma | `filterSites()` (current) | Kept as deprecated compatibility. |
| `coverage(commaData)` | comma | `siteCoverage()` (current) | Kept as deprecated compatibility. |
| `SummarizedExperiment` base class | comma | `RangedSummarizedExperiment` (Schema v2) | Objects created before the reset should be recreated. |

## Major rewrites

The two largest structural changes were the v0.3.0 vectorization (replacing loop-based, hardcoded functions with `findOverlaps()`-based, genome-agnostic ones) and the Schema v2 reset (moving positions into `rowRanges()`, deriving `mod_context`, and adding layered assays and result layers). Both are recorded in [Design decisions](background--design-decisions).

## Roadmap

| Version | Phase | Status |
|---|---|---|
| 0.2.0 | Schema v2, commaKit rename, result layers, assay provenance | Done |
| 0.2.x | Test quality, parser hardening, docs synchronization | In progress |
| 0.x.y | Real-data examples, performance benchmarks, Bioconductor hardening | Planned |
| 0.99.0 | Bioconductor submission version | Future |
| 1.0.0 | Stable public release | Future |
