# Result layers

Active contributors: carl-stone

## Purpose

Differential-methylation results are stored as named result layers on a `commaData` object, allowing multiple `diffMethyl` runs to coexist while one remains the default. This page documents the result-layer registry (`resultLayers()`), where the results and their provenance live in metadata, and the compatibility mirror that copies the active run into bare `dm_*` rowData columns. The design follows decision D-014: results are named, additive, and provenance-tracked, with a single active default.

## Directory layout

| File | Responsibility |
|---|---|
| `R/result_layers.R` | `resultLayers()`, registry, `.addDiffMethylResultLayer()`, active-result mirror |
| `R/accessors.R` | The `[` subset method that keeps result layers row-consistent |

## Key abstractions

| Abstraction | Where defined | Summary |
|---|---|---|
| `resultLayers(object)` | `R/result_layers.R` | Returns a `DataFrame` registry of named result runs |
| Result registry | `R/result_layers.R` (`.diffMethylResultRegistry`) | Assembles records from metadata, back-filling legacy layouts |
| Result record | `R/result_layers.R` (`.makeDiffMethylResultRecord`) | Fields: `name`, `role`, `type`, `source`, `result_cols`, `params`, `timestamp`, `package_version` |
| Active-result mirror | `R/result_layers.R` (`.setActiveDiffMethylResult`) | Copies the default run's columns into `mcols(rowRanges())` |
| Add-layer path | `R/result_layers.R` (`.addDiffMethylResultLayer`) | Stores a new named run and optionally makes it the default |

## How it works

```mermaid
graph TD
  DM[diffMethyl run] --> ADD[.addDiffMethylResultLayer]
  ADD --> RES[metadata: diffMethyl_results\nname -> DataFrame]
  ADD --> LAY[metadata: diffMethyl_result_layers\nname -> record]
  ADD -->|make_default| DEF[metadata: diffMethyl_default_result,\ndiffMethyl_result_cols, diffMethyl_params]
  ADD -->|make_default| MIR[mcols rowRanges: dm_* columns]
  RES --> RL[resultLayers DataFrame]
  LAY --> RL
  DEF --> RL
```

### Metadata storage

Named result runs are stored under these `metadata(object)` entries:

- `diffMethyl_results`: a list mapping each result name to its `DataFrame` of result columns (one row per site).
- `diffMethyl_result_layers`: a registry mapping each name to a provenance record.
- `diffMethyl_default_result`: the name of the active default run.
- `diffMethyl_result_cols` and `diffMethyl_params`: the active run's column names and parameters.

`.diffMethylResultRegistry()` reconstructs missing records from the stored results and back-fills a `diffMethyl` entry from legacy `diffMethyl_result_cols` when needed, so older objects still list correctly.

### resultLayers() output

`resultLayers(object)` returns a `DataFrame` with one row per result layer and columns `name`, `role`, `type`, `source`, `is_default`, `method`, `formula`, `reference`, `treatment`, `mod_context` (`CharacterList`), `mod_type` (`CharacterList`), `motif` (`CharacterList`), `p_adjust_method`, `min_coverage`, `alpha`, `result_cols` (`CharacterList`), `timestamp`, and `package_version`. Most descriptive fields are read from each run's stored `params`.

### The dm_* compatibility mirror

When a run is the default (`make_default = TRUE`), `.setActiveDiffMethylResult()` mirrors it into bare columns on `mcols(rowRanges(object))`. It first drops any previously mirrored result columns (identified via `.knownDiffMethylResultCols()`), then copies the active run's `result_cols` into `mcols`. The core columns are `dm_pvalue`, `dm_padj`, and `dm_delta_beta`. This keeps a single active result visible as ordinary rowData while all named runs remain available in metadata. The default result name is `"diffMethyl"` (`.DIFFMETHYL_DEFAULT_RESULT_NAME`) unless another is set.

### Adding a result layer

`.addDiffMethylResultLayer()`:

- validates the result name against `^[A-Za-z][A-Za-z0-9_.:-]*$`;
- requires `result_data` to have one row per site and to contain every declared `result_col`;
- refuses to overwrite an existing name unless `overwrite = TRUE`;
- stores the result `DataFrame` and its record in metadata;
- when `make_default = TRUE`, mirrors the run into `dm_*` columns and records it as the default;
- revalidates with `validObject(object)`.

### Row consistency under subsetting

Because results are stored per site in metadata, subsetting must keep them aligned. The `[` method in `R/accessors.R` records a temporary row index, delegates to the `RangedSummarizedExperiment` subset, then calls `.subsetDiffMethylResultLayers()` to subset each stored result `DataFrame` by the retained rows.

## Integration points

- How runs are produced and named is documented in [diffMethyl testing and result layers](features--differential-methylation).
- The subset behavior that keeps result layers aligned is documented in [Accessors and filterSites](features--accessors-and-filtering).
- The `dm_*` field definitions are in [Assay and metadata field reference](reference--data-models).
- The object that holds these layers is described in [commaData](primitives--commadata).

## Entry points for modification

- To change the registry columns or back-fill logic, edit `resultLayers()` and `.diffMethylResultRegistry()` in `R/result_layers.R`.
- To change how new runs are validated, stored, or mirrored, edit `.addDiffMethylResultLayer()` and `.setActiveDiffMethylResult()` in `R/result_layers.R`.
- To change the core result columns, edit `.DIFFMETHYL_CORE_RESULT_COLS` in `R/result_layers.R`.

## Key source files

| File | Role |
|---|---|
| `R/result_layers.R` | Registry, records, add-layer path, `dm_*` mirror |
| `R/accessors.R` | `[` subset method preserving result-layer alignment |
