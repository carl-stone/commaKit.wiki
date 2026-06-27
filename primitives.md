# Primitives

Active contributors: Carl Stone

## Purpose

This section documents the foundational domain objects that every commaKit function reads or returns. commaKit is built around a single S4 container, `commaData`, that holds bacterial DNA methylation data from Oxford Nanopore callers. The other primitives describe how matrices, analysis runs, and site identity are layered onto and derived from that container.

## The four foundational objects

| Object | What it is | Page |
|---|---|---|
| commaData | The central S4 class extending `RangedSummarizedExperiment`. Holds genomic sites, assay matrices, per-sample metadata, and registries. | [commaData](primitives--commadata) |
| Assay layers | Named `SummarizedExperiment` assays with a provenance registry. Raw evidence layers stay immutable; derived layers are added under unique names. | [Assay layers](primitives--assay-layers) |
| Result layers | Named differential methylation runs stored in `metadata()`, with the active run mirrored into `dm_*` row data columns. | [Result layers](primitives--result-layers) |
| Sites and mod_context | The conceptual model of a 1-bp site, its `mod_type` and `motif`, the computed `mod_context`, and the display-only `site_key`. | [Sites and mod_context](primitives--sites-and-mod-context) |

## How they relate

`commaData` is the root container. Its assay slot is governed by the assay-layer registry, and its `metadata()` holds the result-layer registry. The rows of the container are sites, whose identity (`mod_type`, `motif`, and the derived `mod_context`) is described conceptually under sites and mod_context. Assay layers describe the columns of evidence per site; result layers describe per-site statistics produced by analysis.

```mermaid
graph TD
    CD[commaData] --> Sites[Sites and mod_context]
    CD --> AL[Assay layers]
    CD --> RL[Result layers]
    AL -.derived from.-> CD
    RL -.written by diffMethyl.-> CD
```

## Related pages

- [Architecture](overview--architecture)
- [Data models](reference--data-models)
- [Differential methylation](features--differential-methylation)
- [Design decisions](background--design-decisions)
