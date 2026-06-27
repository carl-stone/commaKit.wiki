# Sites and mod_context

Active contributors: Carl Stone

## Purpose

This page explains how commaKit identifies a methylation site and how it derives the `mod_context` that drives analysis. These conventions are the basis for alignment, filtering, and the per-context analysis loop, and they are codified in design decisions D-001, D-011, and D-012. See [Design decisions](background--design-decisions).

## Key abstractions

| Term | Meaning | Where it lives |
|---|---|---|
| Site | A single 1-bp reference position, one `commaData` row | `rowRanges()` in `R/commaData_class.R` |
| `mod_type` | The chemical modification; a factor with levels `6mA`, `5mC`, `4mC` | `mcols(rowRanges())$mod_type` |
| `motif` | The sequence context (for example `GATC`, `CCWGG`); `NA` for Dorado/Megalodon | `mcols(rowRanges())$motif` |
| `mod_context` | Composite of `mod_type` and `motif`, computed on demand, not stored | `.computeModContext()` in `R/accessors.R` |
| `site_key` | A human-readable display label only | `siteInfo()` in `R/accessors.R` |

## How it works

### A site is a position

Each row of a `commaData` object is one 1-bp `GRanges` range, and the validity rule in `R/commaData_class.R` rejects any range whose width is not 1. A site therefore corresponds to exactly one strand-specific reference position carrying one `mod_type` and one `motif`.

### mod_context is computed, not stored

`mod_context` is derived from `mod_type` and `motif` by `.computeModContext()` in `R/accessors.R`:

```r
.computeModContext <- function(mod_type, motif) {
  mod_type <- as.character(mod_type)
  ifelse(is.na(motif), mod_type, paste(mod_type, motif, sep = "_"))
}
```

When motif is known, the result is `mod_type_motif`, for example `6mA_GATC` or `5mC_CCWGG`. When motif is `NA` (Dorado and Megalodon data), it falls back to `mod_type` alone, for example `6mA`. It never produces a literal `6mA_NA`. Because the value is recomputed by `modContexts()` and `siteInfo()` whenever needed, there is no stored `mod_context` column to fall out of sync (design decision D-011).

### site_key is a label, never a key

`siteInfo()` builds a `site_key` such as `chr_sim:50176:+:6mA:GATC` by pasting chromosome, position, strand, `mod_type`, and `motif`. This string exists for human readability in tables and plots. It is never used to match or align sites. Alignment is done by genomic position with `GenomicRanges::findOverlaps()` plus explicit `mod_type` and `motif` checks (design decision D-012). Matching on coordinates avoids the fragility of string keys when motif is `NA` or formatting differs across callers.

```mermaid
graph LR
    Pos["1-bp position + strand"] --> Site[Site / commaData row]
    MT["mod_type (6mA/5mC/4mC)"] --> Site
    MO["motif (GATC, CCWGG, or NA)"] --> Site
    Site -->|computed| Ctx["mod_context: 6mA_GATC<br/>or 6mA when motif NA"]
    Site -->|display only| Key["site_key: chr_sim:50176:+:6mA:GATC"]
```

### Why analyses loop by mod_context, not mod_type

Differential methylation runs independently per `mod_context` group by default (design decision D-001). Pooling by `mod_type` alone would mix biologically distinct events that share a modification type but occur in different sequence contexts, for example 6mA at GATC motifs (Dam methyltransferase) versus 6mA detected elsewhere. Looping by `mod_context` keeps each motif-specific signal separate, while multiple-testing correction is still applied genome-wide across all tested contexts. See [Differential methylation](features--differential-methylation).

## Integration points

- `filterSites()` and the results filters validate and select by `mod_type`, `motif`, and `mod_context`, computing the context on demand. See [commaData](primitives--commadata).
- The constructor uses position plus `mod_type`/`motif` overlap to merge per-sample data. See [Data import](features--data-import).

## Key source files

| File | Role |
|---|---|
| `R/accessors.R` | `.computeModContext()`, `modContexts()`, `siteInfo()`, `site_key` construction |
| `R/commaData_class.R` | 1-bp site invariant and `mod_type` factor levels |
| `R/results_methods.R` | Per-context filtering for results extraction |

## Related pages

- [commaData](primitives--commadata)
- [Differential methylation](features--differential-methylation)
- [Data import](features--data-import)
- [Design decisions](background--design-decisions)
- [Data models](reference--data-models)
