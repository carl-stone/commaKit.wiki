# Differential methylation

Active contributors: Carl Stone

## Purpose

Differential methylation testing identifies sites whose methylation differs
between two sample conditions. `diffMethyl()` is the main entry point, analogous
to `DESeq2::DESeq()`: it takes a [commaData](primitives--commadata) object,
fits a statistical model per site, and returns the same object enriched with
per-site results stored as a named [result layer](primitives--result-layers)
and mirrored to bare `dm_*` columns in `rowData`. `results()` and
`filterResults()` extract those results as tidy data frames.

Testing runs once per modification context rather than pooling across the whole
object (see [Sites and mod_context](primitives--sites-and-mod-context)), and
multiple-testing correction is applied genome-wide across every context tested in
a single call.

## Key functions

| Function | File | Description |
|---|---|---|
| `diffMethyl()` | `R/diffMethyl.R` | Main differential methylation entry point: validates inputs, resolves the two-level design, loops per `mod_context`, dispatches to a backend, applies genome-wide correction, and stores a result layer. |
| `.resolveDiffMethylDesign()` | `R/diffMethyl_helpers.R` | Interprets the one-sided formula, enforces the single two-level contrast contract, and resolves reference/treatment levels. |
| `.runQuasiF()` | `R/quasi_f.R` | Quasi-binomial F-test backend with empirical Bayes dispersion shrinkage (package-native, count-aware). |
| `.runMethylKit()` | `R/methylkit_wrapper.R` | Default backend wrapping `methylKit::calculateDiffMeth()` (logistic regression, SLIM correction). |
| `.runLimma()` | `R/limma_wrapper.R` | limma `eBayes` moderated t-test backend on M-value-transformed data. |
| `.applyMultipleTesting()` | `R/multiple_testing.R` | Genome-wide p-value adjustment wrapping `stats::p.adjust()`. |
| `results()` | `R/results_methods.R` | Extract a result layer as a tidy `data.frame` or `GRanges`. |
| `filterResults()` | `R/results_methods.R` | Filter results by adjusted p-value and absolute effect size. |

## How it works

### Formula and design contract

`diffMethyl()` accepts a one-sided formula naming a single two-level comparison
variable, for example `~ condition`. `.resolveDiffMethylDesign()`
(`R/diffMethyl_helpers.R`) parses the formula and enforces the v1 contract:

- Exactly one untransformed RHS variable. Multi-factor formulas, interactions,
  offsets, transformed terms, and continuous covariates are intentionally not
  yet interpreted and fail with a clear error directing the user to run a single
  two-group comparison per call.
- The named variable must exist in `sampleInfo(object)` / `colData()` and must
  have exactly two distinct levels; one level or more than two levels is an
  error.
- The reference level is the supplied `reference`, or the first factor level, or
  the alphabetically first value, matching R's default contrast behaviour. The
  reported `dm_delta_beta` is the non-reference (treatment) level minus the
  reference level.

### Per-context loop and correction

```mermaid
flowchart TD
  A[diffMethyl object, formula] --> B[Validate inputs and backend deps]
  B --> C[Resolve two-level design: ref / treatment levels]
  C --> D[Select mod contexts to test]
  D --> E{For each mod_context}
  E --> F[Subset sites; apply min_coverage NA-masking]
  F --> G[Dispatch to backend: methylkit / quasi_f / limma]
  G --> H[Per-site pvalue, delta_beta, per-group mean beta]
  H --> E
  E --> I[Collect pvalues across all contexts]
  I --> J[Genome-wide BH correction p.adjust]
  J --> K[Store named result layer + mirror dm_* into rowData]
```

When `mod_context = NULL` (default), every context present in the object is
tested independently; `mod_type` and `motif` arguments narrow the set, and
`mod_context` takes precedence over both. Within each context the methylation,
coverage, and optional count assays (`mod_counts`, `canonical_counts`,
`other_mod_counts`) are subset to that context's sites, and any sample with
coverage below `min_coverage` (default 5) has its beta value masked to `NA`
before the backend runs. Each backend returns a per-site `pvalue`, a
`delta_beta` effect size, and one `mean_beta_<level>` column per condition level.

Because this design separates biologically distinct events (for example 6mA at
GATC from cytosine modifications at GATC), the per-context loop is a core
contract (see [Design decisions](background--design-decisions), D-001). After
all contexts are tested, the raw p-values are pooled and corrected together by
`.applyMultipleTesting()` (`R/multiple_testing.R`), so the false-discovery-rate
control is genome-wide across all tested contexts in the call rather than
per-context (D-003). Sites that belong to no tested context, or that were
untestable, remain `NA` and are excluded from correction.

### Backends

All four backends are dispatched from the per-context loop in `R/diffMethyl.R`
and report `dm_delta_beta` on the original beta scale (0-1), even when the model
fits on a transformed scale, so effect sizes stay comparable across methods.

- `method = "methylkit"` (default, `R/methylkit_wrapper.R`): wraps
  `methylKit::calculateDiffMeth()` (logistic regression with SLIM correction).
  It is the default for compatibility with established methylKit workflows.
- `method = "quasi_f"` (`R/quasi_f.R`): the preferred package-native,
  count-aware option. It fits a per-site quasi-binomial GLM, collects per-site
  dispersion and residual degrees of freedom, applies empirical Bayes shrinkage
  with `limma::squeezeVar()`, and evaluates a moderated t-statistic against a
  t-distribution with `d0 + df` degrees of freedom (a quasi-likelihood F-test).
  Requires `limma`.
- `method = "limma"` (`R/limma_wrapper.R`): transforms beta to M-values
  (`M = log2((n_mod + alpha) / (n_unmod + alpha))`, pseudocount `alpha`, default
  0.5), fits per-site OLS with `limma::lmFit()`, and applies `limma::eBayes()`
  variance shrinkage. Effect sizes are still reported on the beta scale, not
  back-transformed from M-value coefficients. Recommended for few replicates.
  Requires `limma`.

The count-aware backends reconstruct modified/unmodified read counts via
`.resolveCountMatrices()`, preferring observed `mod_counts`/`canonical_counts`/
`other_mod_counts` assays when present and otherwise reconstructing from beta and
coverage.

### methylKit zero-coverage and zero-variance handling

`methylKit::calculateDiffMeth()` crashes on sites with no within-group variance
(all samples fully methylated or fully unmethylated) because its internal reshape
assumes two samples. `.runMethylKit()` filters those zero-variance sites out
before building `methylRaw` objects and assigns them `p = NA`. It also removes
sites where all samples have zero total coverage (which can happen after
`min_coverage` masking) before calling `calculateDiffMeth()`, since `glm.fit`
otherwise errors; these sites likewise retain `p = NA`. See
[Pitfalls](background--pitfalls) for the methylKit zero-coverage behaviour.
methylKit warnings (boundary fitted probabilities, non-convergence) are collected
and summarized once per type rather than emitted per site.

### Output columns and result layers

Each call produces the columns:

- `dm_pvalue`: raw per-site p-value.
- `dm_padj`: adjusted p-value (Benjamini-Hochberg by default).
- `dm_delta_beta`: treatment-minus-reference mean methylation on the beta scale.
- `dm_mean_beta_<condition>`: one column per condition level with per-group mean
  beta.

Results are stored as a named result layer in
`metadata(object)$diffMethyl_results` and listed by `resultLayers()` (see
[Result layers](primitives--result-layers)). Unnamed calls write to the
compatibility layer `"diffMethyl"`; explicit `result_name` values let several
runs coexist. By default (`make_default = TRUE`) the active layer is mirrored
into the bare `dm_*` columns of `rowData` so existing `results()` and plotting
workflows keep working.

`results()` (`R/results_methods.R`) returns a tidy `data.frame` (or `GRanges`
with `as = "GRanges"`) for a chosen layer, joining site information with the
result columns and supporting `mod_type` / `motif` / `mod_context` filtering.
`filterResults()` wraps it to keep only sites with `dm_padj <= padj` and
`abs(dm_delta_beta) >= delta_beta`, dropping `NA` rows.

## Integration points

- Operates on a [commaData](primitives--commadata) object's methylation,
  coverage, and count assays plus `colData()` sample metadata.
- Reads sites grouped by `mod_context` (see
  [Sites and mod_context](primitives--sites-and-mod-context)).
- Writes [result layers](primitives--result-layers) and mirrored `dm_*`
  rowData columns.
- Downstream, [Enrichment analysis](features--enrichment-analysis) uses the significant
  sites from `filterResults()` together with the annotation list-columns from
  [Site annotation](features--site-annotation), and [Visualization](features--visualization)
  plots p-values and effect sizes.

## Entry points for modification

- To change the supported design contract (e.g. add multi-factor formulas), edit
  `.resolveDiffMethylDesign()` in `R/diffMethyl_helpers.R`.
- To change the per-context loop, coverage masking, result assembly, or result
  layer storage, edit `diffMethyl()` in `R/diffMethyl.R`.
- To add or change a statistical backend, edit `R/quasi_f.R`,
  `R/methylkit_wrapper.R`, or `R/limma_wrapper.R`, and dispatch it from the loop
  in `R/diffMethyl.R`.
- To change multiple-testing behaviour, edit `.applyMultipleTesting()` in
  `R/multiple_testing.R`.
- To change how results are extracted or filtered, edit `results()` and
  `filterResults()` in `R/results_methods.R`.

## Key source files

| File | Role |
|---|---|
| `R/diffMethyl.R` | `diffMethyl()` main function: validation, per-context loop, correction, result-layer storage. |
| `R/diffMethyl_helpers.R` | Design resolution, group-stat computation, count reconstruction, result assembly. |
| `R/quasi_f.R` | `.runQuasiF()` quasi-binomial F-test backend. |
| `R/methylkit_wrapper.R` | `.runMethylKit()` backend and methylKit warning summarization. |
| `R/limma_wrapper.R` | `.runLimma()` M-value `eBayes` backend. |
| `R/multiple_testing.R` | `.applyMultipleTesting()` genome-wide p-value adjustment. |
| `R/results_methods.R` | `results()` and `filterResults()` extraction and filtering. |
