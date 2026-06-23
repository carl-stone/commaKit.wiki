# Assay and result layers

commaKit uses two parallel layer registries on every `commaData` object: an **assay layer** registry that tracks provenance for each quantitative matrix, and a **result layer** registry that stores named differential methylation analysis runs. Both registries live in `metadata(object)` and are surfaced by the public `assayLayers()` and `resultLayers()` views. Raw evidence is preserved alongside derived transformations, and multiple analysis runs coexist without overwriting each other, while a backward-compatible default is mirrored into the slots that older workflows expect.

## Purpose

- Preserve raw evidence assays (`methylation`, `coverage`, `mod_counts`, `canonical_counts`, `other_mod_counts`) as immutable input, never overwritten in place by package APIs.
- Let derived transformations (filtered betas, normalised coverage, count reconciliations) be stored as explicitly named assay layers with full provenance: type, source, parent assays, method, timestamp, and package version.
- Let each `diffMethyl()` run be stored as a named result layer so multiple methods, thresholds, or filters can coexist on one object.
- Keep the active/default result mirrored into bare `dm_*` columns in `rowData` so existing `results()` and plotting workflows keep working without referencing layer names.
- Provide compact public registry views (`assayLayers()`, `resultLayers()`) for inspecting what is stored and which layer is the default for each role.

## Key abstractions

| Abstraction | Role | Where it lives |
|---|---|---|
| Assay provenance | `metadata(object)$assay_provenance`, a named list with one record per assay layer | `R/assay_layers.R` |
| Assay defaults | `metadata(object)$assay_defaults`, mapping role names (e.g., `methylation`, `coverage`) to the assay name that currently serves that role | `R/assay_layers.R` |
| `.addAssayLayer()` | Internal writer: attaches a matrix as a named assay, records provenance, optionally marks it as default for one or more roles | `R/assay_layers.R` |
| `assayLayers()` | Public S4 method returning a `DataFrame` registry of all assay layers with provenance and default status | `R/assay_layers.R` |
| `.assayLayerDefaults()` | Reconciles explicit defaults, provenance `default_for` entries, and canonical-role inference from present assays | `R/assay_layers.R` |
| DM result registry | `metadata(object)$diffMethyl_result_layers`, a named list of result records, plus `metadata(object)$diffMethyl_results` holding the aligned `DataFrame` tables | `R/result_layers.R` |
| `.addDiffMethylResultLayer()` | Internal writer: stores a named result `DataFrame`, records provenance, optionally mirrors it into `rowData` as bare `dm_*` columns and marks it default | `R/result_layers.R` |
| `.setActiveDiffMethylResult()` | Drops existing `dm_*` columns from `mcols(rowRanges())` and writes the selected layer's columns as the new active mirror | `R/result_layers.R` |
| `resultLayers()` | Public S4 method returning a `DataFrame` registry of all DM result layers with method, formula, filters, and default status | `R/result_layers.R` |
| `.DIFFMETHYL_DEFAULT_RESULT_NAME` | The canonical name `"diffMethyl"` used for unnamed compatibility runs | `R/result_layers.R` |

## How it works

### Assay layers

Raw evidence assays are attached at construction time by the parsers and constructor. The package treats them as canonical input and does not mutate them in place. Derived transformations are added via `.addAssayLayer()`, which (1) validates the assay name and matrix dimensions, (2) attaches the matrix through `assay(object, name) <- value`, (3) records a provenance entry under `metadata(object)$assay_provenance`, and (4) optionally updates `metadata(object)$assay_defaults` so the new layer becomes the default for one or more roles (e.g., `methylation`, `coverage`).

`.assayLayerDefaults()` reconciles three sources of truth: explicit `assay_defaults` entries, `default_for` fields inside provenance records, and canonical role inference from the fixed role map `.ASSAY_LAYER_DEFAULT_ROLES` for any present assay that has no explicit default. This means a freshly constructed object with only the raw assays still reports sensible defaults without any explicit metadata being written.

```mermaid
flowchart TD
    subgraph Construction
        P[Parsers / constructor] --> R[Raw evidence assays<br/>methylation, coverage, mod_counts, ...]
        R --> AP[assay_provenance records]
    end
    subgraph Derived
        T[Transformation function] --> AL[.addAssayLayer]
        AL --> AN[assay object, name = value]
        AL --> AP2[assay_provenance name record]
        AL --> AD[assay_defaults role = name]
    end
    subgraph View
        AV[assayLayers object] --> AR[.assayLayerDefaults reconciliation]
        AR --> OUT[DataFrame: assay, role, type, source, is_default, default_for, parent_assays, method, timestamp, package_version]
    end
    AP --> AV
    AP2 --> AV
    AD --> AV
```

The v1 layer policy is intentionally minimal: raw evidence assays are immutable by convention, transformations are stored as named derived layers with provenance and parent assays rather than replacing raw data, and filtering returns a subset `commaData` with all assay layers subset to the same rows/samples (no hidden lazy views).

### Result layers

Each `diffMethyl()` run produces a `DataFrame` of result columns (`dm_pvalue`, `dm_padj`, `dm_delta_beta`, and one `dm_mean_beta_<condition>` per condition level). `.addDiffMethylResultLayer()` stores that table under `metadata(object)$diffMethyl_results[[result_name]]` and records a provenance entry under `metadata(object)$diffMethyl_result_layers[[result_name]]` containing the method, formula, reference/treatment levels, filters, correction method, `min_coverage`, `alpha`, result column names, timestamp, and package version.

When `make_default = TRUE` (the default), `.setActiveDiffMethylResult()` first drops any existing `dm_*` columns from `mcols(rowRanges(object))` (using `.knownDiffMethylResultCols()` to find them across all layers) and then writes the selected layer's columns as bare `dm_*` columns. The layer name is recorded in `metadata(object)$diffMethyl_default_result`, and the legacy `diffMethyl_result_cols` and `diffMethyl_params` metadata entries are updated to point at the active layer. This mirror keeps `results()`, `filterResults()`, and plotting functions working without explicit layer references.

Unnamed runs (`result_name = NULL`) write to the compatibility layer name `"diffMethyl"` and may overwrite it on repeated calls. Named runs (e.g., `"quasi_f.min5"`, `"limma.alpha05"`) are kept distinct unless `overwrite = TRUE`. The guard prevents overwriting the active default with `make_default = FALSE`, because that would leave the `rowData` mirror out of sync with the registered default.

```mermaid
flowchart TD
    DM[diffMethyl run] --> RDF[result DataFrame: dm_pvalue, dm_padj, dm_delta_beta, dm_mean_beta_*]
    RDF --> ALR[.addDiffMethylResultLayer]
    ALR --> MDR[metadata diffMethyl_results name = DataFrame]
    ALR --> MRL[metadata diffMethyl_result_layers name = record]
    ALR -->|make_default = TRUE| SAD[.setActiveDiffMethylResult]
    SAD --> DROP[Drop existing dm_* cols from mcols rowRanges]
    DROP --> WRITE[Write layer cols as bare dm_* into mcols]
    WRITE --> DEF[metadata diffMethyl_default_result = name]
    DEF --> LEGACY[Update diffMethyl_result_cols, diffMethyl_params]
    MDR --> RL[resultLayers view]
    MRL --> RL
    DEF --> RL
```

### Backward compatibility

The registry helpers tolerate older objects that predate the named-layer system. `.diffMethylResultRegistry()` back-fills records for any `diffMethyl_results` entries lacking a provenance record, and falls back to the legacy `diffMethyl_result_cols` metadata when no registry exists. `.diffMethylDefaultResultName()` resolves the default from `diffMethyl_default_result`, then `diffMethyl_params$result_name`, then the canonical `"diffMethyl"` name, then a single-layer registry. This means objects written before named layers were introduced still report a valid default and work with `results()` and `filterResults()`.

### Subset behaviour

`.subsetDiffMethylResultLayers()` re-rows all stored result `DataFrame`s when a `commaData` is subsetted, so layers stay aligned with the remaining sites. Assay layers are subset automatically by the `SummarizedExperiment` machinery.

## Integration points

- **Parsers and constructor**: attach raw evidence assays and seed initial provenance. See [commaData container](systems--comma-data).
- **`diffMethyl()`**: the primary writer of result layers. See [Differential methylation](systems--differential-methylation).
- **`results()` / `filterResults()`**: resolve a layer name (default or explicit) via `.resolveDiffMethylResultName()` and read from `.diffMethylResultData()`. See [Differential methylation](systems--differential-methylation).
- **Plotting and enrichment**: consume the mirrored `dm_*` columns in `rowData`, so they work without layer awareness as long as a default is set.
- **Architecture**: both layer systems are part of the core container contract. See [Architecture overview](overview--architecture).
- **Data model**: layer registries are stored in `metadata(object)`. See [Data models](reference--data-models).

## Entry points for modification

| To change | Touch |
|---|---|
| Add a new derived assay transformation | Call `.addAssayLayer()` with a unique `assay_name`, `type`, `source`, `parent_assays`, and optional `default_for` role. Do not overwrite raw evidence assays. |
| Change assay default resolution | `.assayLayerDefaults()` and `.ASSAY_LAYER_DEFAULT_ROLES` / `.ASSAY_LAYER_DEFAULT_TYPES` / `.ASSAY_LAYER_DEFAULT_SOURCES` in `R/assay_layers.R`. |
| Change result layer storage or mirror semantics | `.addDiffMethylResultLayer()` and `.setActiveDiffMethylResult()` in `R/result_layers.R`. Preserve the invariant that the `rowData` mirror matches the registered default. |
| Add a new result layer type (non-DM) | `.makeDiffMethylResultRecord()` and `.diffMethylResultRegistry()` currently assume `role = "diffMethyl"`. Generalising the registry is the seam to extend. |
| Change the public registry views | `assayLayers()` in `R/assay_layers.R` and `resultLayers()` in `R/result_layers.R`. Both return `S4Vectors::DataFrame` with list-columns via `IRanges::CharacterList`. |
| Change backward-compatibility fallbacks | `.diffMethylResultRegistry()`, `.diffMethylDefaultResultName()`, and `.diffMethylResultData()` in `R/result_layers.R`. |

When editing either layer system, preserve the contracts in [R/AGENTS.md](../../R/AGENTS.md): raw evidence assays are immutable by convention, derived layers carry provenance, the active default result is always mirrored into `rowData`, and subsetting keeps all layers aligned.

## Key source files

| File | Responsibility |
|---|---|
| `R/assay_layers.R` | Assay provenance records, `.addAssayLayer()`, `.assayLayerDefaults()`, `assayLayers()` S4 generic and method, default role/type/source maps |
| `R/result_layers.R` | DM result registry, `.addDiffMethylResultLayer()`, `.setActiveDiffMethylResult()`, `.diffMethylResultRegistry()`, `.diffMethylDefaultResultName()`, `.resolveDiffMethylResultName()`, `.subsetDiffMethylResultLayers()`, `resultLayers()` S4 generic and method |

## See also

- [Differential methylation](systems--differential-methylation) -- the primary writer and consumer of result layers
- [commaData container](systems--comma-data) -- S4 class, constructor, and accessors
- [Architecture overview](overview--architecture) -- system architecture with Mermaid diagrams
- [Analysis workflow](features--analysis-workflow) -- end-to-end user workflow
- [Data models](reference--data-models) -- `commaData` class schema reference
- [Design decisions](background--design-decisions) -- rationale for architectural choices
