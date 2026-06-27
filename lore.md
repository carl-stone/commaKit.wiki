# Project history

commaKit is an R/Bioconductor package for bacterial DNA methylation analysis from Oxford Nanopore data. It has lived under three names and through a multi-year dormancy before its 2026 revival. This page traces the major eras, long-standing features, deprecations, rewrites, and growth trajectory.

## Eras

### Era 1: Origin as CoMMA (June 2022)

The package began as **CoMMA** (Comparison of Microbial Methylated Adenines). The first commit landed on **2022-06-13** with an initial scaffold, followed by README updates and a methylKit file the same day. By **June 2022** the package shipped v0.1.0, including `annotateMethylSites`, `annotateTSS`, and `methylRollingMedian`, bundled with 9 MG1655-specific datasets.

### Era 2: Rename to comma and parser foundation (June to December 2022)

In **June 2022**, v0.2.0 (historical) renamed CoMMA to **comma** and introduced the `commaData` S4 class, a modkit parser, a Megalodon parser, `findMotifSites`, and `loadAnnotation`. The MG1655-specific data was removed in favor of synthetic example data. By **December 2022**, v0.3.0 consolidated three annotation functions into a single `annotateSites()`, added `slidingWindow()`, `methylomeSummary()`, `coverageDepth()`, `varianceByDepth()`, and `writeBED()`, and cleared root-directory clutter. Later in **December 2022**, v0.4.0 introduced `diffMethyl()` with beta_binomial and methylkit backends plus a full Dorado BAM parser.

### Era 3: Plotting, M-values, and Bioconductor prep (February 2023)

In **February 2023**, v0.5.0 added seven plot functions (`plot_methylation_distribution`, `plot_genome_track`, `plot_metagene`, `plot_volcano`, `plot_heatmap`, `plot_pca`, `plot_coverage`) alongside two vignettes and new ComplexHeatmap and ggrepel dependencies. Also in **February 2023**, v0.6.0 added `mValues()` and switched PCA to use M-values internally, while preparing for Bioconductor submission. A single trailing commit in **February 2023** marked the end of active development before the gap.

### Era 4: Dormancy (February 2023 to March 2026)

The project went dormant for roughly three years. No commits landed between **February 2023** and **March 2026**. The codebase and its APIs were effectively frozen at the v0.6.0 state during this window.

### Era 5: Revival as commaKit (March to June 2026)

Development resumed in **March 2026** with an intense burst of 98 commits that month. The current v0.2.0 is a schema v2 rewrite that renamed **comma** to **commaKit**, switched the core class from `SummarizedExperiment` to `RangedSummarizedExperiment`, introduced layered assays with provenance, derived `mod_context` on demand, added named result layers, and expanded differential methylation to three backends (methylkit, quasi_f, limma). Enrichment analysis, TSS profile plots, and an import troubleshooting vignette were added, bringing the total to four vignettes. Parser hardening work continued through **June 2026**, including tab-delimiter detection in the modkit parser, count-based beta computation, and Dorado CIGAR handling, recorded as ADRs under `docs/adr/`.

In **June 2026** the project also hardened its process and observability. A PR-only policy replaced the earlier direct-to-main exceptions (no commits land on `main` outside a PR), `styler` formatting and per-file test-timing CI workflows were added, and an opt-in observability layer (`R/logger.R`) introduced structured JSON logging and contextual Sentry-style error tracking wired into the `commaData()` constructor. An automatic wiki-refresh GitHub Action followed. Most recently (**June 2026**), an agent-readiness guardrails layer landed: `inst/scripts/readiness-checks.R` enforces oversized-file, debt-marker, and `AGENTS.md` link rules through both pre-commit hooks and an `agent-readiness.yaml` CI workflow, a gitleaks secret-scan job and Renovate dependency-update config (`renovate.json`) were added, and the logger gained sensitive-field redaction so secrets and emails never reach breadcrumbs or error events.

## Longest-standing features

Several features have persisted from the earliest era through the 2026 rewrite:

- **Methylkit integration** (since June 2022): present from the first commit as a methylKit file and later formalized as the `methylkit` backend in `diffMethyl()`.
- **Site annotation** (since June 2022): began as `annotateMethylSites` and `annotateTSS`, was consolidated into `annotateSites()` in December 2022, and remains a core verb.
- **Rolling window statistics** (since June 2022): introduced as `methylRollingMedian`, later generalized into `slidingWindow()`.
- **Synthetic example data** (since June 2022): replaced the MG1655-specific datasets in v0.2.0 and remains the basis for vignettes and tests.
- **Volcano and PCA plots** (since February 2023): carried forward through the schema v2 rewrite.

## Deprecated features

- **`annotateMethylSites`, `annotateTSS`, `methylRollingMedian`** (deprecated December 2022): replaced by `annotateSites()` and `slidingWindow()` in v0.3.0.
- **MG1655-specific datasets** (removed June 2022): the 9 organism-specific datasets from v0.1.0 were removed when the package generalized to non-MG1655 genomes.
- **Megalodon parser** (effectively deprecated after 2026): the Megalodon caller was discontinued by Oxford Nanopore, and the 2026 rewrite focused parser investment on modkit and Dorado.
- **`coverage(commaData)`** (deprecated 2026): aliased to `siteCoverage(object)` because `IRanges::coverage()` has a different Bioconductor meaning.
- **Plain `SummarizedExperiment` parent** (superseded March 2026): the schema v2 rewrite moved `commaData` to `RangedSummarizedExperiment` so genomic coordinates live in `rowRanges()`.

## Major rewrites

- **Schema v2 rewrite (March to June 2026):** the largest single rewrite in the project's history. Renamed the package from comma to commaKit, moved from `SummarizedExperiment` to `RangedSummarizedExperiment`, introduced layered assays with provenance, derived `mod_context` on demand as `paste(mod_type, motif, sep = "_")`, added named result layers, and expanded differential methylation from two backends to three (adding `quasi_f` and `limma`).
- **Annotation consolidation (December 2022):** three separate annotation functions (`annotateMethylSites`, `annotateTSS`, `methylRollingMedian`) were collapsed into `annotateSites()` with list-column associations in `CharacterList`, `IntegerList`, and `NumericList`.
- **Dorado BAM parser (December 2022, hardened 2026):** the full Dorado BAM parser landed in v0.4.0 and was significantly hardened in the 2026 revival to handle CIGAR strings and distinguish read-level skips from call-level drops.

## Growth trajectory

The project's commit cadence tells a bimodal story. The first era (June 2022 to February 2023) produced 46 commits across 4 months of activity, establishing the core API and plotting layer. After a three-year dormancy, the revival era (March 2026 to June 2026) produced 287 commits across 4 months, roughly six times the original cadence. The 2026 revival is dominated by parser hardening, the schema v2 rewrite, the new enrichment and TSS-profile features, and, most recently, an observability layer plus CI/process and agent-readiness hardening. The test suite grew from supporting a few functions to about 12,200 lines covering 43 test files, exceeding the 11,779 lines of source they exercise.
