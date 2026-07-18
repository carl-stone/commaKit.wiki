# Differential methylation

Active contributors: carl-stone

## Purpose

Differential methylation testing is the core analysis in commaKit. `diffMethyl()`
takes a `commaData` object with samples in two conditions, fits a per-site
statistical model within each modification context, and returns the same object
enriched with per-site test results. It is the methylation analogue of
`DESeq2::DESeq()`: one call in, an annotated object out.

The design enforces three commaKit-specific contracts that keep bacterial
methylation results biologically meaningful:

- Test by `mod_context` (modification type crossed with motif), not just
  modification type, so `6mA_GATC` and `6mA_ACCACC` are never pooled (D-001).
- Report effect sizes on the beta scale (0-1) regardless of the backend's
  internal parameterization (D-002).
- Apply a single genome-wide multiple-testing correction across every context
  tested in one call (D-003).

## Directory layout

`diffMethyl()` and its supporting code live in `R/`:

- `R/diffMethyl.R` - the exported `diffMethyl()` entry point and control flow.
- `R/diffMethyl_helpers.R` - design resolution, group means, count
  reconstruction, and result assembly shared by all backends.
- `R/methylkit_wrapper.R`, `R/limma_wrapper.R`, `R/quasi_f.R` - the statistical
  backends (see [Statistical backends](features--differential-methylation--backends)).
- `R/results_methods.R` - `results()` and `filterResults()` extractors.
- `R/result_layers.R` - named result-layer registry and the `dm_*` mirror.

## Key abstractions

| Abstraction | Where | What it is |
|---|---|---|
| `diffMethyl()` | `R/diffMethyl.R` | Main entry point; loops over mod contexts, dispatches to a backend, applies genome-wide correction, stores a result layer. |
| `.resolveDiffMethylDesign()` | `R/diffMethyl_helpers.R` | Validates the two-level contract from the formula and reference level. |
| `.computeDiffMethylGroupStats()` | `R/diffMethyl_helpers.R` | Computes per-group mean beta and `delta_beta` (treatment minus reference). |
| `.resolveCountMatrices()` | `R/diffMethyl_helpers.R` | Reconstructs modified/unmodified read counts from beta and coverage, preferring observed count assays when present. |
| `.assembleDiffMethylResult()` | `R/diffMethyl_helpers.R` | Packs `pvalue`, `delta_beta`, and per-level mean beta into a standard backend result frame. |
| Result layer + `dm_*` mirror | `R/result_layers.R` | Named result stored in metadata; active layer mirrored into bare `dm_*` `rowData` columns. |
| `results()` / `filterResults()` | `R/results_methods.R` | Tidy extraction and threshold filtering. |

## How it works

`diffMethyl()` validates inputs, resolves the design, loops over each
modification context independently, dispatches each context to the selected
backend, then corrects p-values once across the whole family before writing a
result layer.

```mermaid
flowchart TD
    A[diffMethyl object, formula, method] --> B[Validate args and dependencies]
    B --> C[Filter sites by mod_context / mod_type / motif]
    C --> D[.resolveDiffMethylDesign: one 2-level variable]
    D --> E[Determine test_contexts]
    E --> F{For each mod_context}
    F --> G[Subset matrices; apply min_coverage: beta to NA below threshold]
    G --> H[Dispatch to backend: methylkit / limma / quasi_f]
    H --> I[Write pvalue, delta_beta, per-group means into full vectors]
    I --> F
    F --> J[Genome-wide p.adjust across ALL contexts at once]
    J --> K[Assemble result_data DataFrame]
    K --> L[Store layer + optional dm_* mirror]
    L --> M[Return enriched commaData]
```

### Per-mod_context looping

The loop key is `mod_context = paste(mod_type, motif, sep = "_")`, computed on
demand from `rowRanges()` metadata. When motif is unavailable (for example
Dorado/Megalodon data), the context falls back to `mod_type`. Sites are selected
per context, and any site not belonging to a tested context receives `NA` across
all `dm_*` columns.

Context selection depends on the arguments:

- `mod_context = NULL` (default): every context present in the object is tested.
- `mod_context` supplied: takes precedence over `mod_type`/`motif`; the object
  is filtered with `filterSites()` first.
- `mod_type` supplied without `mod_context`: the loop is restricted to contexts
  whose modification-type prefix matches.

Each context is tested inside a `tryCatch()`. If one context fails, a warning is
emitted and that context is skipped with `NA` results; other contexts still
complete.

### Formula handling

The formula is a one-sided formula naming exactly one two-level comparison
variable, for example `~ condition`. `.resolveDiffMethylDesign()` enforces this
contract strictly:

- Exactly one RHS term of order 1. Interactions, offsets, transformed terms, and
  multiple terms are rejected with a clear message (expanded design support is
  tracked in issue #215).
- The variable must exist in `colData(object)` and contain no `NA`.
- It must have exactly two distinct levels. Fewer than two, or more than two,
  errors out; for multi-level variables the guidance is to subset to the two
  groups you want to compare.

The reference level is chosen by the `reference` argument, or automatically:
the first factor level if the column is a factor, otherwise the alphabetically
first value (matching R's default contrast behaviour). `dm_delta_beta` is always
the non-reference (treatment) level mean minus the reference level mean, so
positive values indicate hypermethylation in treatment.

### Genome-wide multiple-testing correction

Every backend returns raw per-site p-values. `diffMethyl()` collects them into a
single genome-wide vector spanning all tested contexts and calls
`stats::p.adjust(pvalue_all, method = p_adjust_method)` once (default `"BH"`).
Untestable sites keep `NA` p-values, but `p.adjust()` still uses the full vector
length as the family size, so correction is not silently inflated by a backend
dropping sites. This is a deliberate design choice: correction is genome-wide
across contexts, not per-context.

### Result columns

The active result layer contributes these bare `dm_*` columns to `rowData`:

| Column | Meaning |
|---|---|
| `dm_pvalue` | Raw p-value from the backend test. |
| `dm_padj` | commaKit's backend-independent adjusted p-value. |
| `dm_delta_beta` | Effect size on the beta scale: treatment mean beta minus reference mean beta. |
| `dm_mean_beta_<condition>` | One column per condition level with per-group mean beta. |
| `dm_methylkit_qvalue` | methylKit q-value; present only on methylKit-produced layers. |

`dm_padj` is always commaKit's own adjusted p-value. The methylKit backend's
native q-value is preserved separately as `dm_methylkit_qvalue` and never
overwrites `dm_padj` (D-015). See [Statistical backends](features--differential-methylation--backends) for the
full contract.

### Extracting and filtering results

`results()` (`R/results_methods.R`) returns a tidy `data.frame` (or `GRanges`
with `as = "GRanges"`), one row per site, combining site metadata (`chrom`,
`position`, `strand`, `mod_type`, and so on) with the selected result layer's
columns. It can filter by `mod_type`, `motif`, or `mod_context`, and select a
non-default layer with `result` / `name` / `result_name`.

`filterResults()` wraps `results()` and keeps sites where
`dm_padj <= padj` and `abs(dm_delta_beta) >= delta_beta` (defaults 0.05 and 0.1),
excluding sites with `NA` in either column.

```r
data(comma_example_data)
dm  <- diffMethyl(comma_example_data, formula = ~condition, mod_type = "6mA")
res <- results(dm)
sig <- filterResults(dm, padj = 0.05, delta_beta = 0.2)
```

### Result layers and the dm_* mirror

Each call can write a named result layer into
`metadata(object)$diffMethyl_results`, letting several analysis runs coexist.
Unnamed calls write to the compatibility layer `"diffMethyl"` and may replace it;
explicit `result_name` values must be unique unless `overwrite = TRUE`. When
`make_default = TRUE` (the default), the new layer becomes the active result and
is mirrored into the bare `dm_*` `rowData` columns so `results()` and plotting
workflows keep working. List layers with `resultLayers(object)`. See
[Result layers](primitives--result-layers).

### Edge cases

- Zero-variance sites: sites where all samples are fully methylated (beta = 1)
  or fully unmethylated (beta = 0) are untestable. The methylKit backend filters
  them before fitting to avoid a crash and assigns `p = NA`.
- Perfect separation / boundary fits: the methylKit backend collapses per-site
  "fitted probabilities numerically 0 or 1" and convergence warnings into a
  single summarized warning; the quasi_f backend retries under
  `suppressWarnings` and leaves unfittable sites as `NA`.
- Zero coverage: sites below `min_coverage` in a sample have their beta set to
  `NA` for that sample. Sites with zero total coverage across all samples are
  removed by the methylKit backend before `calculateDiffMeth()` to avoid a
  `glm.fit` crash; they retain `p = NA` (gotcha G-001).
- Too few testable sites: limma and quasi_f need at least two complete/testable
  sites to estimate the empirical Bayes prior; otherwise the context returns all
  `NA`.

## Integration points

- Consumes `methylation`, `coverage` (via `siteCoverage()`), and the optional
  count assays `mod_counts`, `canonical_counts`, `other_mod_counts` from the
  input `commaData` object.
- Reads sample metadata from `colData()` to resolve the design.
- Produces result layers consumed by `results()`, `filterResults()`, plotting
  (volcano and heatmap), and [Enrichment](features--enrichment), which maps
  significant sites up to genes.
- Requires optional Bioconductor packages depending on the method: `methylKit`
  for `"methylkit"`, `limma` for `"limma"` and `"quasi_f"`.

## Entry points for modification

- Add or change a backend: implement a `.runX()` returning the standard result
  frame from `.assembleDiffMethylResult()`, then dispatch inside the loop in
  `R/diffMethyl.R`. See [Statistical backends](features--differential-methylation--backends).
- Change design/contrast rules: `.resolveDiffMethylDesign()` in
  `R/diffMethyl_helpers.R` (multi-level support tracked in issue #215).
- Change effect-size or count reconstruction: `.computeDiffMethylGroupStats()`
  and `.resolveCountMatrices()` in `R/diffMethyl_helpers.R`.
- Change result storage or the `dm_*` mirror: `R/result_layers.R`.
- Change extraction/filtering behaviour: `R/results_methods.R`.

## Key source files

| File | Role |
|---|---|
| `R/diffMethyl.R` | `diffMethyl()` entry point, context loop, genome-wide correction. |
| `R/diffMethyl_helpers.R` | Design resolution, group stats, count reconstruction, result assembly. |
| `R/methylkit_wrapper.R` | Default methylKit backend. |
| `R/limma_wrapper.R` | limma eBayes backend on M-values. |
| `R/quasi_f.R` | Native quasi-likelihood F-test backend. |
| `R/results_methods.R` | `results()` and `filterResults()`. |
| `R/result_layers.R` | Named result-layer registry and `dm_*` mirror. |

## Related pages

- [Statistical backends](features--differential-methylation--backends)
- [Result layers](primitives--result-layers)
- [The commaData object](primitives--commadata)
- [Annotation](features--annotation)
- [Enrichment](features--enrichment)
- [Design decisions](background--design-decisions)
