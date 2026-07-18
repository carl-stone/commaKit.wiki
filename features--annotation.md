# Annotation

Active contributors: carl-stone

## Purpose

`annotateSites()` maps each 1-bp methylation site in a `commaData` object to the
genomic features around it (genes, CDS, rRNA, tRNA, binding sites, and so on)
and records every association it finds. Following design decision D-004, it
stores all associations per site as parallel list-columns rather than collapsing
to a single closest feature. This preserves the full site-to-feature
relationship that downstream metagene plots and enrichment analyses depend on.
This page documents the list-column model, the three retention modes
(overlap, proximity, metagene), the `findOverlaps()`-based mapping, and how the
results feed visualization and enrichment.

## Directory layout

| Path | Role |
|---|---|
| `R/annotateSites.R` | `annotateSites()` and its internal unified backend, window expansion, circular-genome handling, and keep-filter |
| `R/load_annotation.R` | `loadAnnotation()` and mcols standardization producing the feature `GRanges` |

## Key abstractions

| Abstraction | Path | Description |
|---|---|---|
| `annotateSites()` | `R/annotateSites.R` | Adds annotation list-columns to `rowData` by overlapping sites against a feature `GRanges` |
| `loadAnnotation()` | `R/load_annotation.R` | Reads GFF3/BED into a `GRanges` with standardized `feature_type` and `name` mcols |
| `.annotateSites_unified()` | `R/annotateSites.R` | Internal backend computing all four parallel list-columns from one `findOverlaps()` call |
| `.expandSiteWindows()` | `R/annotateSites.R` | Builds per-site search windows, splitting origin-crossing windows on circular chromosomes |
| `.applyKeepFilter()` | `R/annotateSites.R` | Subsets/drops list-columns per the `keep` mode |

## How it works

### Feature source

Features come either from the `features` argument (a `GRanges`) or, when
`features = NULL`, from `annotation(object)` stored at construction. The feature
`GRanges` must carry a type column (`feature_col`, default `"feature_type"`) and
a name column (`name_col`, default `"name"`). `loadAnnotation()` guarantees both
columns exist for GFF3 and BED input; see
[loadAnnotation and the constructor](data-import/index.md).

### List-column model (design D-004)

`annotateSites()` extends `rowData` with up to four strictly parallel
list-columns, so element `j` of every column refers to the same association for
a given site:

| Column | Type | Meaning |
|---|---|---|
| `feature_types` | `CharacterList` | Feature type for each associated feature |
| `feature_names` | `CharacterList` | Feature name for each associated feature |
| `rel_position` | `IntegerList` | Signed, strand-aware distance in bp: 0 inside, negative upstream, positive downstream |
| `frac_position` | `NumericList` | Fractional position in [0, 1] inside a feature (TSS = 0, TTS = 1, strand-aware), `NA` outside |

Each `metadata_cols` entry `X` is passed through as a parallel `X_values`
`CharacterList`, preserving the parallel invariant. Intergenic sites, and sites
with no feature within `window`, receive length-0 list elements in every column
rather than being dropped or collapsed. The design never uses a
`distanceToNearest()` first-hit; every feature within the window is retained.

### Mapping with findOverlaps

The backend expands each site by `window` bp (default 50) into a search window,
runs a single `GenomicRanges::findOverlaps()` (strand-ignored) against the
features, deduplicates site/feature hit pairs, and then computes
`rel_position` and `frac_position` from feature coordinates and strand. For
circular chromosomes, windows that cross the origin are split into two segments
so `findOverlaps()` sees both, and `rel_position` is recomputed modulo the
genome size. Genome sizes and circularity come from the `Seqinfo` on
`rowRanges()`, never from hardcoded organisms.

```mermaid
flowchart TD
  S["1-bp sites<br/>rowRanges() GRanges"] --> W[".expandSiteWindows()<br/>site +/- window bp"]
  F["features GRanges<br/>feature_type / name"] --> FO
  W --> FO["GenomicRanges::findOverlaps()<br/>(ignore.strand)"]
  FO --> C["compute per hit:<br/>rel_position (signed, strand-aware)<br/>frac_position (0-1 inside)"]
  C --> L["splitAsList by site<br/>parallel list-columns"]
  L --> K[".applyKeepFilter(keep)"]
  K --> RD["rowData list-columns<br/>feature_types / feature_names /<br/>rel_position / frac_position / *_values"]
```

### The three modes

The `keep` argument selects which associations and columns are retained.
`.applyKeepFilter()` uses `S4Vectors::mendoapply()` to subset all list-columns
in parallel, preserving their typed `List` subclasses.

| `keep` | Retains | Drops | Use |
|---|---|---|---|
| `"all"` (default) | All associations within the window, all four columns | none | Full relationship for custom analysis |
| `"overlap"` | Only associations where `rel_position == 0` (site inside a feature); features labelled intergenic elsewhere | `rel_position`, `frac_position` | Feature-type/name assignment per site |
| `"proximity"` | All associations with signed distance to each feature | `frac_position` | Nearest-feature and upstream/downstream analysis |
| `"metagene"` | Only inside-feature associations with fractional position | `rel_position` | Strand-aware position within features |

### Signed position conventions

`rel_position` is 0 when the site is inside the feature. On `+`/`*` strands,
smaller coordinates are upstream (negative) and larger coordinates are
downstream (positive); on `-` strands the sign is flipped so that upstream is
biologically upstream. `frac_position` places the TSS at 0 and the TTS at 1,
strand-aware, and is `NA` for sites outside any feature. For 1-bp features the
denominator is floored at 1 to avoid division by zero.

## Integration points

- Input features are produced by [loadAnnotation and the constructor](data-import/index.md)
  and retrieved through `annotation()`; see
  [accessors and filtering](features--accessors-and-filtering).
- Output list-columns surface through `siteInfo()` alongside coordinates and
  `mod_context`.
- Metagene plotting consumes the `frac_position` column; see
  [plot_metagene uses annotateSites](features--visualization).
- Enrichment analysis consumes the annotated gene associations; see
  [enrichment consumes annotated genes](features--enrichment).
- Column-level detail is catalogued in [the field reference](reference--data-models).

## Entry points for modification

- Change annotation columns or the parallel invariant: edit
  `.annotateSites_unified()` in `R/annotateSites.R`, keeping all list-columns
  strictly parallel and length-0 elements for no-hit sites.
- Adjust retention behavior: edit `.applyKeepFilter()` and the `keep` roxygen
  documentation in `R/annotateSites.R`.
- Change circular-genome handling: edit `.expandSiteWindows()` and
  `.circularFeatureRelPosition()`.
- Support new feature-file formats or mcols: edit `loadAnnotation()` and
  `.standardizeAnnotationMcols()` in `R/load_annotation.R`.
- After roxygen edits run `Rscript -e "devtools::document()"`.

## Key source files

| Path | Contents |
|---|---|
| `R/annotateSites.R` | `annotateSites()`, `.annotateSites_unified()`, `.expandSiteWindows()`, `.circularFeatureRelPosition()`, `.applyKeepFilter()`, `.subsetAnnotationListColumns()` |
| `R/load_annotation.R` | `loadAnnotation()`, `.annotationFileExt()`, `.standardizeAnnotationMcols()` |
