# Result layers

Active contributors: Carl Stone

## Purpose

Result layers let multiple differential methylation runs coexist in one `commaData` object. Each call to `diffMethyl()` can write a named layer, while the active run is mirrored into bare `dm_*` row data columns for backward compatibility with code and plots that read those columns directly. This is the subject of design decision D-014. See [Design decisions](background--design-decisions).

## Key abstractions and accessors

| Name | What it is | Source |
|---|---|---|
| `metadata()$diffMethyl_results` | Named list of per-site result `DataFrame`s, one per run | `R/result_layers.R` |
| `metadata()$diffMethyl_result_layers` | Provenance registry: method, formula, filters, columns, timestamp, version | `R/result_layers.R` |
| `metadata()$diffMethyl_default_result` | Name of the active run | `R/result_layers.R` |
| `dm_*` row data columns | Active run mirrored into `mcols(rowRanges())` (`dm_pvalue`, `dm_padj`, `dm_delta_beta`, and more) | `R/result_layers.R` |
| `resultLayers()` | Tabular registry of all named runs | `R/result_layers.R` |
| `results()` | Tidy result extraction, defaulting to the active layer | `R/results_methods.R` |
| `filterResults()` | Threshold filter over `results()` | `R/results_methods.R` |
| `.addDiffMethylResultLayer()` | Internal writer used by `diffMethyl()` | `R/result_layers.R` |

## How it works

### Writing a run

`.addDiffMethylResultLayer()` (in `R/result_layers.R`) stores the result table under its name in `metadata()$diffMethyl_results`, records a provenance entry in `metadata()$diffMethyl_result_layers`, and, when `make_default = TRUE`, mirrors the result columns into the `dm_*` row data columns via `.setActiveDiffMethylResult()` and sets `diffMethyl_default_result`. Before mirroring, any previously mirrored result columns are dropped from the row ranges mcols so layers do not bleed into each other.

A repeated unnamed run replaces the compatibility layer named `diffMethyl` (the default name). A named run must use a unique name unless `overwrite = TRUE`, which prevents accidental clobbering of prior analyses.

```mermaid
graph TD
    DM["diffMethyl()"]
    Add[".addDiffMethylResultLayer()"]
    Store["metadata: diffMethyl_results[name]"]
    Prov["metadata: diffMethyl_result_layers[name]"]
    Active["metadata: diffMethyl_default_result = name"]
    Mirror["dm_* columns in rowRanges mcols"]
    DM --> Add
    Add --> Store
    Add --> Prov
    Add -->|make_default| Active
    Add -->|make_default| Mirror
    Store --> RL["resultLayers()"]
    Prov --> RL
```

### Reading runs

`resultLayers()` lists every registered run as a `DataFrame` (name, role, type, source, `is_default`, method, formula, reference/treatment, mod_context/mod_type/motif filters, p-adjust method, min coverage, alpha, result columns, timestamp, version). `results()` and `filterResults()` default to the active layer and can fetch an older named layer through the `result`, `name`, or `result_name` argument; passing more than one of these with conflicting values is an error. When the object is bracket-subset, stored result layers are subset in step with the rows.

## Integration points

- `diffMethyl()` (`R/diffMethyl.R`) is the sole writer of result layers, through `.addDiffMethylResultLayer()`.
- Plotting and reporting functions read either the mirrored `dm_*` columns or `results()` output.
- Bracket subsetting on `commaData` calls `.subsetDiffMethylResultLayers()` to keep stored layers aligned. See [commaData](primitives--commadata).

## Entry points for modification

- Add a result column: ensure `diffMethyl()` passes it in `result_cols` so it is stored and mirrored.
- Change registry columns: edit the `resultLayers()` method in `R/result_layers.R`.
- Change active-layer mirroring: edit `.setActiveDiffMethylResult()` in `R/result_layers.R`.

## Key source files

| File | Role |
|---|---|
| `R/result_layers.R` | Registry, provenance, `resultLayers()`, `.addDiffMethylResultLayer()`, `.setActiveDiffMethylResult()` |
| `R/results_methods.R` | `results()` and `filterResults()` |
| `R/diffMethyl.R` | Producer that writes result layers |

## Related pages

- [Differential methylation](features--differential-methylation)
- [commaData](primitives--commadata)
- [Data models](reference--data-models)
- [Design decisions](background--design-decisions)
