# Differential methylation

`diffMethyl()` is the central statistical entry point for identifying differentially methylated sites between two conditions. It mirrors the DESeq2 `DESeq()` + `results()` workflow: one call fits a model per site, applies genome-wide multiple-testing correction, and stores results as named layers on the `commaData` object. Three swappable statistical backends (methylkit, quasi_f, limma) share a common per-`mod_context` looping and correction harness so that effect sizes (`dm_delta_beta`) remain comparable across methods.

## Purpose

- Provide a single, validated function for two-group differential methylation testing of bacterial nanopore data.
- Keep analysis modification-type agnostic by looping over `mod_context` (`mod_type` x `motif`) rather than pooling biologically distinct events.
- Offer three statistical backends with different trade-offs for replicate count and convergence behaviour, without changing the downstream results interface.
- Apply genome-wide multiple-testing correction across all tested contexts in a single `diffMethyl()` call.
- Persist every analysis run as a named result layer so multiple methods or parameter sets can coexist on one object.

## Key abstractions

| Abstraction | Role | Where it lives |
|---|---|---|
| `diffMethyl()` | Orchestrator: validates inputs, loops over `mod_context`, dispatches to a backend, applies correction, writes a result layer | `R/diffMethyl.R` |
| `.resolveDiffMethylDesign()` | Validates the two-level contrast contract and resolves reference/treatment levels | `R/diffMethyl_helpers.R` |
| `.resolveCountMatrices()` | Reconciles beta/coverage with optional observed count assays (`mod_counts`, `canonical_counts`, `other_mod_counts`) | `R/diffMethyl_helpers.R` |
| `.runMethylKit()` | Default backend: wraps `methylKit::calculateDiffMeth()` (logistic regression, SLIM correction) | `R/methylkit_wrapper.R` |
| `.runQuasiF()` | Count-aware backend: per-site quasibinomial GLM with `limma::squeezeVar()` empirical Bayes dispersion shrinkage | `R/quasi_f.R` |
| `.runLimma()` | M-value backend: `limma::lmFit()` + `limma::eBayes()` moderated t-test | `R/limma_wrapper.R` |
| `.applyMultipleTesting()` | Thin wrapper around `stats::p.adjust()`, applied genome-wide across all contexts | `R/multiple_testing.R` |
| `results()` / `filterResults()` | DESeq2-style extraction and threshold filtering of a result layer | `R/results_methods.R` |
| `.addDiffMethylResultLayer()` | Stores a named result layer and optionally mirrors it into `rowData` as bare `dm_*` columns | `R/result_layers.R` |
| `resultLayers()` | Public registry view of all stored DM result layers | `R/result_layers.R` |

## How it works

`diffMethyl()` runs in four phases: design resolution, per-`mod_context` backend dispatch, genome-wide correction, and result-layer storage.

```mermaid
flowchart TD
    A[diffMethyl object, formula, method] --> B[.resolveDiffMethylDesign<br/>validate two-level contrast]
    B --> C[Determine test_contexts<br/>mod_context, mod_type, or all]
    C --> D[Loop over each mod_context]
    D --> E[Subset assays, apply min_coverage]
    E --> F{method}
    F -->|methylkit| G[.runMethylKit<br/>logistic regression + SLIM]
    F -->|quasi_f| H[.runQuasiF<br/>quasibinomial GLM + squeezeVar]
    F -->|limma| I[.runLimma<br/>M-values + lmFit + eBayes]
    G --> J[Collect pvalue, delta_beta, mean_beta]
    H --> J
    I --> J
    J --> K{More contexts?}
    K -->|yes| D
    K -->|no| L[.applyMultipleTesting<br/>genome-wide p.adjust]
    L --> M[.addDiffMethylResultLayer<br/>named layer + dm_* mirror]
    M --> N[commaData with results]
```

### Design contract

`.resolveDiffMethylDesign()` enforces a single two-level RHS variable per call (e.g., `~ condition`). Multi-factor formulas, interactions, offsets, and transformed terms are rejected with a pointer to planned expanded-design support. The reference level is resolved from the `reference` argument, the factor level order, or alphabetical order (matching R's default contrast behaviour). The reported `dm_delta_beta` is always treatment minus reference.

### Per-mod_context looping

When `mod_context = NULL` (default), every `mod_type` x `motif` combination present in the object is tested independently. Sites not belonging to a tested context receive `NA` in all `dm_*` columns. Testing by `mod_context` rather than `mod_type` alone prevents spurious pooling of biologically distinct methylation events, for example 6mA at GATC (Dam methyltransferase) versus cytosine modifications at GATC (likely artefactual). Explicit `mod_context`, `mod_type`, or `motif` arguments further restrict the loop.

### Backends

| Backend | Model | Empirical Bayes | Dependency | When to use |
|---|---|---|---|---|
| `methylkit` (default) | Logistic regression on modified/unmodified counts | SLIM p-value correction inside methylKit | methylKit (Suggests) | Compatibility with established methylKit workflows; robust for small n |
| `quasi_f` | Per-site quasibinomial GLM | `limma::squeezeVar()` on per-site dispersions (quasi-likelihood F-test, edgeR-style) | limma (Suggests) | General-purpose count-aware alternative; handles convergence/zero-variance issues |
| `limma` | OLS on M-values `M = log2((n_mod + alpha) / (n_unmod + alpha))` | `limma::eBayes()` variance shrinkage | limma (Suggests) | Few replicates per group (n < 3); complete-case sites only |

All three backends return the same standardised data frame: `pvalue`, `delta_beta`, and one `mean_beta_<level>` column per condition level. `delta_beta` is always reported on the original 0-1 beta scale, even when the backend operates on M-values or log-odds internally. This keeps effect sizes comparable across methods even when p-values differ.

### Count reconciliation

`.resolveCountMatrices()` prefers observed count assays (`mod_counts`, `canonical_counts`, `other_mod_counts`) when present and reconstructs modified/unmodified counts from beta and coverage otherwise. When `other_mod_counts` is present alongside `canonical_counts`, non-target modifications are added to the unmodified denominator so it matches total coverage. This keeps the count-aware backends (quasi_f, limma) consistent with the coverage definition used elsewhere in the package.

### Genome-wide multiple testing correction

`.applyMultipleTesting()` wraps `stats::p.adjust()` and is called once on the full-length p-value vector after all contexts have been tested. Correction is therefore genome-wide across all tested contexts in a single `diffMethyl()` call, not per-context. Sites with `NA` p-values (untestable, below `min_coverage`, or skipped due to convergence failure) are passed through as `NA` and excluded from the correction denominator. The default method is Benjamini-Hochberg (`"BH"`); `p_adjust_method` accepts any value in `stats::p.adjust.methods`.

### Result columns

Each run writes these columns to the result layer (and, when `make_default = TRUE`, mirrors them into `rowData` as bare `dm_*` columns):

| Column | Meaning |
|---|---|
| `dm_pvalue` | Raw p-value from the backend test |
| `dm_padj` | Adjusted p-value (BH by default), genome-wide across contexts |
| `dm_delta_beta` | Effect size: treatment mean beta minus reference mean beta (0-1 scale) |
| `dm_mean_beta_<condition>` | One column per condition level with per-group mean beta |

Analysis parameters and result column names are stored in `metadata(object)$diffMethyl_params` and `metadata(object)$diffMethyl_result_cols`.

### DESeq2-style results interface

`results(object, result = NULL, mod_type = NULL, motif = NULL, mod_context = NULL, as = c("data.frame", "GRanges"))` extracts a selected result layer as a tidy data frame (or `GRanges` with result columns in `mcols`). `filterResults(object, padj = 0.05, delta_beta = 0.1, ...)` is a convenience wrapper that returns only sites passing both thresholds. Both accept `result`/`name`/`result_name` (aliases) to select a non-default layer, plus `mod_type`, `motif`, and `mod_context` filters.

See [Assay and result layers](systems--assay-and-result-layers) for how named layers are stored and registered.

## Integration points

- **Upstream**: `diffMethyl()` consumes `methylation()` and `siteCoverage()` assay layers plus optional count assays. Sites come from `rowRanges()`; sample groups come from `colData()` (typically the `condition` column).
- **Downstream**: `results()` and `filterResults()` feed plotting (`plot_volcano()`, `plot_heatmap()`, `plot_ma()`) and enrichment (`enrichMethylation()`).
- **Layer system**: each run is stored via `.addDiffMethylResultLayer()` and listed by `resultLayers()`. The active default layer is mirrored into `rowData` `dm_*` columns for backward compatibility. See [Assay and result layers](systems--assay-and-result-layers).
- **Container contract**: `diffMethyl()` returns the same `commaData` object enriched with result columns and metadata. See [commaData container](systems--comma-data) and the [architecture overview](overview--architecture).
- **Workflow**: `diffMethyl()` sits between annotation and enrichment in the standard pipeline. See [Analysis workflow](features--analysis-workflow).

## Entry points for modification

| To change | Touch |
|---|---|
| Add a new statistical backend | Add a `.run<Backend>()` function returning the standardised data frame, then add a branch to the `method` dispatch in `R/diffMethyl.R`. Preserve per-`mod_context` looping and beta-scale `delta_beta` reporting. |
| Change the design contract (multi-level, covariates) | `.resolveDiffMethylDesign()` in `R/diffMethyl_helpers.R` currently enforces one two-level variable. Expanded design support is tracked separately. |
| Change multiple-testing scope | `.applyMultipleTesting()` in `R/multiple_testing.R`. The genome-wide-once contract is a core guarantee; per-context correction would change FDR semantics. |
| Change result storage or mirror behaviour | `.addDiffMethylResultLayer()` and `.setActiveDiffMethylResult()` in `R/result_layers.R`. |
| Change the results extraction interface | `results()` and `filterResults()` generics/methods in `R/results_methods.R`. |
| Adjust count reconciliation | `.resolveCountMatrices()` and `.reconstructModifiedCounts()` in `R/diffMethyl_helpers.R`. |

When editing any backend, preserve the core contracts documented in [R/AGENTS.md](../../R/AGENTS.md): per-`mod_context` analysis, genome-wide multiple-testing semantics, beta-scale effect sizes, and modification-type agnostic behaviour.

## Key source files

| File | Responsibility |
|---|---|
| `R/diffMethyl.R` | `diffMethyl()` orchestrator: validation, context loop, backend dispatch, correction, layer storage |
| `R/diffMethyl_helpers.R` | `.resolveDiffMethylDesign()`, `.computeDiffMethylGroupStats()`, `.resolveCountMatrices()`, `.reconstructModifiedCounts()` |
| `R/methylkit_wrapper.R` | `.runMethylKit()` default backend and `.emitMethylKitWarnings()` warning summariser |
| `R/quasi_f.R` | `.runQuasiF()` quasibinomial GLM with `squeezeVar` empirical Bayes dispersion shrinkage |
| `R/limma_wrapper.R` | `.runLimma()` M-value backend with `lmFit` + `eBayes` |
| `R/multiple_testing.R` | `.applyMultipleTesting()` wrapper around `stats::p.adjust()` |
| `R/results_methods.R` | `results()` and `filterResults()` S4 generics and methods |
| `R/result_layers.R` | `.addDiffMethylResultLayer()`, `.diffMethylResultRegistry()`, `resultLayers()` and layer helpers |

## See also

- [Assay and result layers](systems--assay-and-result-layers) -- how named DM result layers are stored and mirrored
- [commaData container](systems--comma-data) -- S4 class, constructor, and accessors
- [Architecture overview](overview--architecture) -- system architecture with Mermaid diagrams
- [Analysis workflow](features--analysis-workflow) -- end-to-end user workflow
- [Data models](reference--data-models) -- `commaData` class schema reference
- [Design decisions](background--design-decisions) -- rationale for architectural choices
