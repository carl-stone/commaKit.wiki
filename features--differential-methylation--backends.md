# Statistical backends

Active contributors: carl-stone

## Purpose

`diffMethyl()` fits a per-site model within each modification context, and the
`method` argument selects which statistical backend does the fitting. commaKit
ships three method names: `"methylkit"` (default), `"limma"`, and `"quasi_f"`
(a quasi-likelihood F-test with a native per-site quasibinomial GLM at its
core). All backends return the same standardized result frame and all report
`dm_delta_beta` on the beta scale (0-1), so effect sizes stay comparable even
when p-values differ. This page explains what each backend computes, when to
prefer it, and two backend contracts that matter for correctness: `dm_padj`
versus the methylKit q-value, and the methylKit zero-coverage / zero-variance
fix.

## Directory layout

- `R/methylkit_wrapper.R` - `.runMethylKit()`, the default backend.
- `R/limma_wrapper.R` - `.runLimma()`, the limma eBayes backend on M-values.
- `R/quasi_f.R` - `.runQuasiF()`, the native quasi-likelihood F-test.
- `R/diffMethyl_helpers.R` - shared helpers: design resolution, count
  reconstruction (`.resolveCountMatrices()`), group means, and the common
  result frame builder (`.assembleDiffMethylResult()`).

## Key abstractions

| Abstraction | Where | What it computes |
|---|---|---|
| `.runMethylKit()` | `R/methylkit_wrapper.R` | Wraps `methylKit::calculateDiffMeth()` (logistic regression). |
| `.runLimma()` | `R/limma_wrapper.R` | OLS on M-values plus `eBayes()` variance shrinkage. |
| `.runQuasiF()` | `R/quasi_f.R` | Per-site quasibinomial GLM plus `squeezeVar()` dispersion shrinkage. |
| Standard result frame | `R/diffMethyl_helpers.R` | `pvalue`, `delta_beta`, `mean_beta_<level>` (methylKit adds `qvalue`). |

## How it works

Every backend receives the same subsetted matrices for one modification context
(beta, coverage, optional count assays), resolves the two-level design, computes
per-group beta means, reconstructs modified/unmodified read counts, and returns
`pvalue` plus `delta_beta` in the common frame. `diffMethyl()` then applies one
genome-wide correction to produce `dm_padj`.

```mermaid
flowchart TD
    A[Subset matrices for one mod_context] --> B[.resolveDiffMethylDesign]
    B --> C[.computeDiffMethylGroupStats: per-group mean beta, delta_beta]
    B --> D[.resolveCountMatrices: n_mod, n_unmod]
    D --> E{method}
    E -->|methylkit| F[methylKit logistic regression]
    E -->|limma| G[M-values then lmFit + eBayes]
    E -->|quasi_f| H[quasibinomial GLM per site + squeezeVar]
    F --> I[.assembleDiffMethylResult: pvalue, delta_beta, means]
    G --> I
    H --> I
    I --> J[diffMethyl applies genome-wide p.adjust to make dm_padj]
```

### methylkit (default)

`.runMethylKit()` converts the per-context matrices into `methylRaw` objects
(one per sample), runs `methylKit::unite()` and
`methylKit::calculateDiffMeth()`, which uses logistic regression, and maps
results back to the original site order by `chrom:position:strand`. It reports
the raw methylKit p-value as `pvalue` and keeps methylKit's own q-value in a
separate `qvalue` column. It requires the `methylKit` Bioconductor package.

Use it when you want compatibility with established methylKit workflows or
results that follow methylKit's logistic-regression conventions.

### limma

`.runLimma()` transforms beta to M-values,
`M = log2((n_mod + alpha) / (n_unmod + alpha))` (default `alpha = 0.5`, a
Beta(0.5, 0.5) prior), fits an OLS model across all sites with
`limma::lmFit()`, and applies empirical Bayes variance shrinkage with
`limma::eBayes()`, borrowing information across sites to stabilize the per-site
variance. Only sites with non-`NA` M-values in all samples enter the fit; others
keep `NA`. Effect sizes are reported on the original beta scale, not
back-transformed from M-value coefficients. It requires `limma`.

Use it for complete datasets with few replicates per group (n < 3), where the
familiar limma empirical-Bayes linear model is desirable.

### quasi_f / beta_binomial

`.runQuasiF()` is a native, count-aware quasi-likelihood F-test built on a
per-site quasibinomial GLM. It runs in three passes:

1. Per-site GLM: `glm(cbind(n_mod, n_unmod) ~ condition, family = quasibinomial())`,
   collecting the Pearson dispersion estimate, residual df, and an "unscaled"
   t-statistic that is independent of the per-site dispersion.
2. Empirical Bayes shrinkage: `limma::squeezeVar()` pools the per-site
   dispersions, fits a log-normal prior, and returns posterior dispersions plus
   a prior degrees-of-freedom scalar.
3. Moderated test: posterior t-statistics are evaluated against a
   t-distribution with `df_prior + df_residual` degrees of freedom.

This is methodologically equivalent to edgeR's quasi-likelihood F-test
(`glmQLFTest`), adapted for methylation proportions rather than RNA-seq counts.
It requires `limma`.

Use it as a good general-purpose alternative for bacterial methylomes when you
want a count-aware model with empirical Bayes dispersion shrinkage and want all
of the multiple-testing correction handled inside commaKit. It is often the best
first alternative when methylKit convergence warnings, zero-variance sites, or
runtime become distracting.

### dm_padj versus the backend q-value contract

`dm_padj` is always commaKit's own backend-independent adjusted p-value. Every
backend returns only raw per-site p-values, and `diffMethyl()` computes `dm_padj`
itself with a single genome-wide `stats::p.adjust()` across all contexts. This
keeps `dm_padj` comparable across backends.

The methylKit backend additionally returns its native q-value. commaKit
preserves that value in a separate `dm_methylkit_qvalue` column, present only on
methylKit-produced result layers, and never lets it overwrite `dm_padj`. The
limma and quasi_f backends do not add a `dm_methylkit_qvalue` column. Downstream
filtering (`filterResults()`) uses `dm_padj`, so significance calls are always
made on commaKit's correction, not a backend-specific quantity (D-015).

### The methylKit zero-coverage and zero-variance fix

`methylKit::calculateDiffMeth()` has two failure modes that `.runMethylKit()`
guards against explicitly:

- Zero within-group variance: when a site has identical counts across all
  samples (all methylated or all unmethylated), methylKit's internal reshaping
  (which hardcodes a 2-sample assumption) produces garbage that cascades into a
  `split()` error. `.runMethylKit()` detects sites where all samples are at
  beta = 1 or beta = 0, drops them before building `methylRaw` objects, and
  assigns them `p = NA`.
- Zero total coverage: `methylKit::unite()` does not remove sites where every
  sample has zero coverage (which happens when all samples fell below
  `min_coverage` and were set to 0). `glm.fit` inside methylKit's `logReg` then
  crashes with "object of type 'closure' is not subsettable". `.runMethylKit()`
  sums coverage columns of the united object and removes zero-total-coverage
  sites before calling `calculateDiffMeth()`; they retain `p = NA`.

Because these untestable sites keep `NA` p-values while `stats::p.adjust()` still
uses the full vector length as the family size, dropping them does not distort
genome-wide correction relative to the limma and quasi_f backends. Per-site GLM
warnings (boundary fitted probabilities, non-convergence) are collapsed into a
single summarized warning per type rather than emitted once per site.

## Integration points

- All backends are called from the context loop in `R/diffMethyl.R` and return
  the frame produced by `.assembleDiffMethylResult()`.
- `.resolveCountMatrices()` (`R/diffMethyl_helpers.R`) supplies modified and
  unmodified counts to every count-aware backend, preferring observed
  `mod_counts` / `canonical_counts` / `other_mod_counts` assays over
  reconstruction from beta and coverage.
- Backend selection determines which optional package is required: `methylKit`
  for the default, `limma` for both `"limma"` and `"quasi_f"`.

## Entry points for modification

- Add a backend: write `.runX(...)` that returns
  `.assembleDiffMethylResult(pvalue, group_stats, cond_levels)`, then add a
  dispatch branch in `R/diffMethyl.R` and to the `method` argument's
  `match.arg` choices.
- Adjust the M-value pseudocount handling: `.runLimma()` in `R/limma_wrapper.R`.
- Adjust dispersion shrinkage: the `squeezeVar()` call in `R/quasi_f.R`.
- Adjust methylKit crash guards or warning summaries: `R/methylkit_wrapper.R`.

## Key source files

| File | Role |
|---|---|
| `R/methylkit_wrapper.R` | Default methylKit backend and crash guards. |
| `R/limma_wrapper.R` | limma eBayes backend on M-values. |
| `R/quasi_f.R` | Native quasi-likelihood F-test backend. |
| `R/diffMethyl_helpers.R` | Shared design/count/result helpers. |
| `R/diffMethyl.R` | Backend dispatch and genome-wide correction. |

## Related pages

- [Differential methylation](features--differential-methylation)
- [Result layers](primitives--result-layers)
- [Design decisions](background--design-decisions)
