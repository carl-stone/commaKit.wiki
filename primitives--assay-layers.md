# Assay layers

Active contributors: carl-stone

## Purpose

commaData stores its numeric matrices as named assay layers. This page documents the assay-layer registry: how `assayLayers()` summarizes the layers, how provenance is recorded and read with `assayProvenance()`, and how derived layers are added additively with `.addAssayLayer()`. The design follows decision D-013: raw evidence layers are immutable under package APIs, and transformations are stored as new, explicitly named derived layers rather than overwriting raw data.

## Directory layout

| File | Responsibility |
|---|---|
| `R/assay_layers.R` | `assayLayers()`, layer records, `.addAssayLayer()`, default-role resolution |
| `R/accessors.R` | `assayProvenance()` accessor and per-assay accessors |
| `R/commaData_constructor.R` | Seeds `assay_provenance` and `assay_defaults` at construction |

## Key abstractions

| Abstraction | Where defined | Summary |
|---|---|---|
| `assayLayers(object)` | `R/assay_layers.R` | Returns a `DataFrame` registry: one row per assay |
| `assayProvenance(object)` | `R/accessors.R` | Returns the raw `metadata(object)$assay_provenance` list |
| `.addAssayLayer()` | `R/assay_layers.R` | Internal: adds a named derived assay matrix with provenance |
| Layer record | `R/assay_layers.R` (`.makeAssayLayerRecord`) | Fields: `type`, `source`, `role`, `parent_assays`, `method`, `params`, `default_for`, `timestamp`, `package_version` |
| Default roles | `R/assay_layers.R` (`.assayLayerDefaults`) | Maps a role (e.g. `methylation`) to the assay that serves it |

## How it works

The registry is derived, not stored as a single table. `assayLayers()` combines three sources: `assayNames(object)`, `metadata(object)$assay_provenance`, and `metadata(object)$assay_defaults`.

```mermaid
graph LR
  AN[assayNames] --> REG[assayLayers DataFrame]
  PROV[metadata: assay_provenance] --> REG
  DEF[metadata: assay_defaults] --> REG
  REG --> COLS[assay, role, type, source,\nis_default, default_for,\nparent_assays, method,\ntimestamp, package_version]
```

### assayLayers() output

`assayLayers(object)` returns a `DataFrame` with one row per assay and columns `assay`, `role`, `type`, `source`, `is_default`, `default_for` (a `CharacterList`), `parent_assays` (a `CharacterList`), `method`, `timestamp`, and `package_version`. Missing provenance for a known raw assay is filled from the default role/type/source tables in `R/assay_layers.R`.

### Roles and defaults

Each layer has a `role` (its semantic slot, such as `methylation`, `coverage`, `mod_counts`, `canonical_counts`, `other_mod_counts`, or `derived`). `metadata(object)$assay_defaults` maps a role to the assay currently serving it, so a derived layer can become the default for a role without removing the raw layer. `.assayLayerDefaults()` resolves the effective default map, falling back to the raw assays present in the object.

### Constructor-seeded provenance

The constructor (`R/commaData_constructor.R`) writes `assay_defaults` and `assay_provenance` for the five raw assays. The provenance `source` and `type` depend on the caller: modkit yields `observed_counts` from `observed_modkit_pileup`; Megalodon marks count assays `unavailable`; Dorado marks `mod_counts`/`canonical_counts` observed from a probability threshold but `other_mod_counts` unavailable.

### Adding a derived layer

`.addAssayLayer()` is the internal path for additive layers. It:

- validates the new assay name against `^[A-Za-z][A-Za-z0-9_.:-]*$`;
- requires `value` to be a matrix with the same dimensions as the object;
- refuses to overwrite an existing assay unless `overwrite = TRUE`;
- requires every entry in `parent_assays` to already exist;
- writes the matrix with `assay(object, name) <- value`;
- records a provenance entry in `metadata(object)$assay_provenance[[name]]`;
- optionally sets the layer as the default for one or more roles via `make_default`/`default_for`;
- revalidates with `validObject(object)`.

This preserves D-013: raw layers remain present and unmodified by package APIs, and derived transformations are named, provenance-tracked additions.

## Integration points

- Per-assay accessors (`methylation`, `siteCoverage`, `modCounts`, `canonicalCounts`, `otherModCounts`) are documented in [Accessors and filterSites](features--accessors-and-filtering).
- Assay field semantics and NA rules are in [Assay and metadata field reference](reference--data-models).
- How raw assays are first populated is in [Parsing caller output and constructing commaData](features--data-import).
- The object that holds these layers is described in [commaData](primitives--commadata).

## Entry points for modification

- To change the registry columns or default-role resolution, edit `assayLayers()` and `.assayLayerDefaults()` in `R/assay_layers.R`.
- To change how derived layers are validated or recorded, edit `.addAssayLayer()` and `.makeAssayLayerRecord()` in `R/assay_layers.R`.
- To change the default provenance seeded at construction, edit the `assay_provenance` block in `R/commaData_constructor.R`.

## Key source files

| File | Role |
|---|---|
| `R/assay_layers.R` | Registry, records, `.addAssayLayer()` |
| `R/accessors.R` | `assayProvenance()` and per-assay accessors |
| `R/commaData_constructor.R` | Seeds default provenance and defaults |
