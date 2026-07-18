# commaData

Active contributors: carl-stone

## Purpose

`commaData` is the central S4 object of the package. It is the object accepted and returned by every commaKit analysis function, and it defines the shared data contract for genome-wide bacterial methylation data from Oxford Nanopore sequencing. This page describes the class, its layout, its S4 validity rules, its `show()` output, and the derived fields (`mod_context`, `site_key`) that other code computes on demand.

## Directory layout

| File | Responsibility |
|---|---|
| `R/commaData_class.R` | Class definition, `setValidity`, `show()` method |
| `R/commaData_constructor.R` | Public `commaData()` constructor |
| `R/accessors.R` | Accessors and derived views over the object |

## Key abstractions

| Abstraction | Where defined | Summary |
|---|---|---|
| `commaData` class | `R/commaData_class.R` | `setClass("commaData", contains = "RangedSummarizedExperiment")`; adds no new slots |
| Validity method | `R/commaData_class.R` | Enforces required columns, 1-bp ranges, `mod_type` factor, assay value invariants |
| `show()` method | `R/commaData_class.R` | Compact console summary of sites, samples, contexts, genome, caller |
| `mod_context` derivation | `R/accessors.R` (`.computeModContext`) | `paste(mod_type, motif, sep = "_")`, or `mod_type` when motif is `NA` |
| `site_key` display label | `R/accessors.R` (`siteInfo`) | `chrom:position:strand:mod_type:motif`, computed for display only |

## How it works

`commaData` extends `RangedSummarizedExperiment` and stores everything in the inherited structure. It defines no additional S4 slots; genome annotation, motif sites, caller, coverage threshold, assay provenance, and result layers all live in `metadata(object)`.

```mermaid
graph TD
  RSE[RangedSummarizedExperiment] --> CD[commaData]
  CD --> RR[rowRanges: GRanges, 1 bp per site]
  CD --> CO[colData: one row per sample]
  CD --> AS[assays: methylation, coverage, counts]
  CD --> MD[metadata: caller, min_coverage, annotation,\nmotifSites, assay_provenance, assay_defaults,\ndiffMethyl_* layers]
  RR --> MC[mcols: mod_type factor, motif]
```

### Layout

- `rowRanges(object)`: a `GRanges` with one 1-bp range per methylation site. Genomic coordinates (chrom, position, strand) live here, never in ordinary row-data columns.
- `mcols(rowRanges(object))`: per-site metadata. Required columns are `mod_type` (factor) and `motif` (character or `NA`). Result columns (`dm_*`) and annotation columns are added here.
- `colData(object)`: per-sample metadata. Required columns are `sample_name` and `replicate`. `condition` is optional container metadata; functions that need a design variable (such as `diffMethyl`) validate that locally.
- `assays`: named matrices, sites x samples. See [Assay layers](primitives--assay-layers).
- `metadata(object)`: `caller`, `min_coverage`, `annotation`, `motifSites`, `assay_provenance`, `assay_defaults`, and the `diffMethyl_*` result-layer entries. See [Result layers](primitives--result-layers).

### Required assays

The validity method requires `methylation` and `coverage`. Count-aware paths may additionally use `mod_counts`, `canonical_counts`, and `other_mod_counts`. The constructor always creates all five assay matrices, storing `NA` in count assays for probability-only callers.

### S4 validity rules

`setValidity("commaData", ...)` in `R/commaData_class.R` enforces:

- `rowRanges` mcols contain the required columns `mod_type` and `motif`.
- All `rowRanges` are 1-bp wide (one range per site); downstream code treats each row as a single position.
- `mod_type` is a factor whose levels are a subset of `c("6mA", "5mC", "4mC")` (the internal `.VALID_MOD_TYPES` set), and whose values are all recognized.
- `motif` is a character vector (`NA` allowed).
- `colData` contains the required columns `sample_name` and `replicate`.
- Required assays `methylation` and `coverage` are present.
- `methylation` values are in `[0, 1]` or `NA` (beta scale).
- `coverage` values are non-negative integer-like or `NA`.
- `mod_counts`, `canonical_counts`, and `other_mod_counts` values are non-negative integer-like or `NA`.
- Where all of `mod_counts`, `canonical_counts`, and `coverage` are present, the per-site sum `mod_counts + canonical_counts + other_mod_counts` does not exceed `coverage` (missing `other_mod_counts` is treated as 0).

### mod_type factor

`mod_type` is stored as a factor with levels drawn from `c("6mA", "5mC", "4mC")`, enforcing valid chemical modification values at the data-structure level. The single source of truth for validity is `.checkModTypeValues()` in `R/accessors.R`, shared by both the class validity method and the `.validateModType()` filter helper.

### mod_context derivation

`mod_context` is not stored; it is computed on demand by `.computeModContext(mod_type, motif)` in `R/accessors.R`:

- when `motif` is known: `paste(mod_type, motif, sep = "_")`, for example `6mA_GATC` or `5mC_CCWGG`;
- when `motif` is `NA` (Dorado/Megalodon callers): just `mod_type`, for example `6mA`.

`modContexts(object)` returns the sorted unique contexts. Analyses default to running independently per `mod_context` group.

### site_key display label

`site_key` is a human-readable label produced by `siteInfo(object)` as `paste(chrom, position, strand, mod_type, motif, sep = ":")`, for example `chr1:512:+:6mA:GATC`. It is computed for display only and is not used to align sites; site alignment uses `GenomicRanges::findOverlaps()` with explicit `mod_type`/`motif` checks.

### show() output

The `show()` method prints a compact multi-line summary: the class name; the site and sample counts; the modification types, motifs (or `not available`), and mod contexts present; sample conditions when present; genome size derived from the attached `Seqinfo` (`seqlengths(object)`); annotation feature count; motif-site count; and the stored `caller` and `min_coverage`.

## Integration points

- The constructor that builds valid instances is documented in [Parsing caller output and constructing commaData](features--data-import).
- Retrieval and subsetting are documented in [Accessors and filterSites](features--accessors-and-filtering).
- The exhaustive field list is in [Assay and metadata field reference](reference--data-models).
- Result columns (`dm_*`) added to `mcols` are documented in [Result layers](primitives--result-layers).

## Entry points for modification

- Changing required columns, required assays, or value invariants: edit `setValidity` in `R/commaData_class.R`, and update accessors, constructor, tests, and docs together.
- Changing valid modification types: edit `.VALID_MOD_TYPES` and `.checkModTypeValues()` (`R/commaData_class.R`, `R/accessors.R`).
- Changing the console summary: edit the `show()` method in `R/commaData_class.R`.

## Key source files

| File | Role |
|---|---|
| `R/commaData_class.R` | Class, validity, `show()` |
| `R/commaData_constructor.R` | Constructor |
| `R/accessors.R` | Accessors, `mod_context`/`site_key` derivation |
