# Assay layers

Active contributors: Carl Stone

## Purpose

Assay layers are the named matrices stored in a `commaData` object. commaKit treats the `SummarizedExperiment` assay slot as a layered store: raw evidence matrices remain present and immutable through package APIs, while transformations are added as explicitly named derived layers with recorded provenance. This mirrors the layered-assay behavior used by DESeq2 and single-cell workflows and is the subject of design decision D-013. See [Design decisions](background--design-decisions).

## Key abstractions and accessors

| Name | What it is | Source |
|---|---|---|
| Raw layers | `methylation`, `coverage`, `mod_counts`, `canonical_counts`, `other_mod_counts`; canonical input evidence, not mutated in place by package APIs | `R/assay_layers.R` |
| Derived layers | Transformations stored under unique assay names with provenance and parent assays | `R/assay_layers.R` |
| `metadata()$assay_provenance` | Per-assay registry of type, source, role, parent assays, method, params, timestamp, and version | `R/assay_layers.R` |
| `metadata()$assay_defaults` | Role-to-assay map naming which layer is the default for each role | `R/assay_layers.R` |
| `assayLayers()` | Public tabular registry view | `R/assay_layers.R` |
| `assayProvenance()` | Raw provenance list accessor | `R/accessors.R` |
| `.addAssayLayer()` | Internal function that adds a derived layer and records provenance | `R/assay_layers.R` |

## How it works

### The registry

`assayLayers()` builds its table from three sources: `assayNames(object)`, `metadata(object)$assay_provenance`, and `metadata(object)$assay_defaults`. For each assay it normalizes a record and returns a `DataFrame` with columns `assay`, `role`, `type`, `source`, `is_default`, `default_for`, `parent_assays`, `method`, `timestamp`, and `package_version`. Layers without an explicit provenance record fall back to default roles and types defined in `R/assay_layers.R` (for example `methylation` has role `methylation` and type `filtered_beta`; the count assays have type `observed_counts`).

`assayProvenance()` (in `R/accessors.R`) returns the raw `metadata(object)$assay_provenance` list, or an empty list for legacy objects.

### Adding derived layers

New layers are added with the internal `.addAssayLayer()`. It validates the layer name, requires a matrix matching the object dimensions, refuses to overwrite an existing assay unless `overwrite = TRUE`, checks that any declared `parent_assays` already exist, writes the matrix into the assay slot, records a provenance entry, optionally marks the layer as the default for one or more roles, and re-validates the object.

```mermaid
graph TD
    Raw["Raw layers (immutable):<br/>methylation, coverage, mod_counts,<br/>canonical_counts, other_mod_counts"]
    Add[".addAssayLayer()"]
    Derived["Named derived layer + provenance record"]
    Reg["metadata: assay_provenance + assay_defaults"]
    View["assayLayers() / assayProvenance()"]
    Raw --> Add
    Add --> Derived
    Add --> Reg
    Derived --> View
    Reg --> View
```

### Layer policy

The v1 policy is intentionally minimal: raw evidence assays are canonical input, transformations are stored as named derived layers rather than replacing raw assays, and filtering returns a subset `commaData` with every layer subset to the same rows and samples (no hidden lazy views).

## Integration points

- The constructor records initial assay provenance, surfaced by `assayProvenance()`.
- Derived-layer producers call `.addAssayLayer()` so their output is registered and discoverable through `assayLayers()`.
- The raw count assays back the `modCounts()`, `canonicalCounts()`, and `otherModCounts()` accessors on `commaData`. See [commaData](primitives--commadata).

## Entry points for modification

- Add a new derived layer type: call `.addAssayLayer()` with an appropriate `type`, `source`, `role`, and `parent_assays`.
- Change default roles or types for raw layers: edit the `.ASSAY_LAYER_DEFAULT_ROLES` / `.ASSAY_LAYER_DEFAULT_TYPES` maps in `R/assay_layers.R`.
- Change the registry columns: edit the `assayLayers()` method in `R/assay_layers.R`.

## Key source files

| File | Role |
|---|---|
| `R/assay_layers.R` | Registry, defaults, `assayLayers()`, `.addAssayLayer()` |
| `R/accessors.R` | `assayProvenance()` and the raw-count accessors |

## Related pages

- [commaData](primitives--commadata)
- [Architecture](overview--architecture)
- [Data models](reference--data-models)
- [Design decisions](background--design-decisions)
