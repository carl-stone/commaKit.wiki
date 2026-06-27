# Architecture

commaKit is a single R/Bioconductor package built around one S4 data container and a pipeline of analysis functions that consume and return that container. The design follows Bioconductor conventions: genomic positions in `GRanges`, sample data in `colData`, and quantitative data in assay matrices.

## High-level architecture

```mermaid
graph TD
    subgraph Input
        MK[modkit pileup BED]
        DR[Dorado BAM]
        MG[Megalodon BED]
    end

    subgraph Core
        CD[commaData S4 object]
        AL[Assay layers]
        RL[Result layers]
    end

    subgraph Analysis
        QC[QC and diagnostics]
        AN[annotateSites]
        DM[diffMethyl]
        EN[enrichMethylation]
    end

    subgraph Output
        PL[Plot functions]
        WB[writeBED]
        RES[results / filterResults]
    end

    MK --> CD
    DR --> CD
    MG --> CD
    CD --> AL
    CD --> RL
    CD --> QC
    CD --> AN
    CD --> DM
    DM --> RL
    RL --> RES
    AN --> EN
    DM --> EN
    CD --> PL
    DM --> PL
    CD --> WB
```

## The commaData container

`commaData` extends `RangedSummarizedExperiment`. This is the central design decision: every function accepts and returns the same object type, so the analysis pipeline is a chain of transformations on a single container.

| Component | Storage location | Contents |
|-----------|-----------------|----------|
| Genomic sites | `rowRanges(object)` | 1-bp `GRanges`, one per methylation site |
| Site metadata | `mcols(rowRanges(object))` | `mod_type` (factor), `motif` (character), `dm_*` result columns |
| Sample metadata | `colData(object)` | `sample_name`, `replicate`, `condition` (optional) |
| Assay matrices | `assays(object)` | `methylation`, `coverage`, `mod_counts`, `canonical_counts`, `other_mod_counts` |
| Genome info | `seqinfo(rowRanges(object))` | Chromosome sizes from `Seqinfo` |
| Annotation | `metadata(object)$annotation` | `GRanges` of genomic features |
| Motif sites | `metadata(object)$motif_sites` | `GRanges` of motif instances |
| Assay provenance | `metadata(object)$assay_provenance` | Per-layer type, source, parent assays |
| DM results | `metadata(object)$diffMethyl_results` | Named result layers with statistics |
| Caller info | `metadata(object)$caller` | "modkit", "dorado", or "megalodon" |

## Layered assay system

Raw evidence assays (`methylation`, `coverage`, `mod_counts`, etc.) are immutable by convention. Derived transformations are added as named layers with full provenance tracking. Each layer records its type, source, parent assays, method, and timestamp. This lets multiple versions of transformed data coexist without overwriting raw evidence.

See [Assay and result layers](systems--assay-and-result-layers) for details.

## Layered result system

Each `diffMethyl()` run can be stored as a named result layer. Multiple analysis runs (different methods, thresholds, or filters) coexist in the same object. The active/default result is mirrored into bare `dm_*` columns in `rowData` for backward compatibility.

See [Differential methylation](systems--differential-methylation) for details.

## Observability layer

A small, opt-in observability layer (`R/logger.R`) emits structured JSON log events and captures Sentry-style error reports with breadcrumbs. It is off by default, adds no dependencies to normal runs, and is wired only into the `commaData()` constructor's parse-then-merge path. See [logging and error tracking](systems--logging).

## Analysis pipeline

The pipeline flows in seven stages:

1. **Construction** -- `commaData()` parses caller files and merges samples by GRanges overlap
2. **QC** -- `methylomeSummary()`, `coverageDepth()`, `varianceByDepth()`, `mValues()`
3. **Annotation** -- `annotateSites()` maps sites to genomic features via `findOverlaps()`
4. **Differential methylation** -- `diffMethyl()` with three backends, looping by `mod_context`
5. **Results extraction** -- `results()` and `filterResults()` with DESeq2-style interface
6. **Enrichment** -- `enrichMethylation()` runs GO/KEGG ORA and GSEA
7. **Visualization** -- eight `plot_*()` functions, all returning ggplot objects

```mermaid
graph LR
    A[commaData constructor] --> B[QC functions]
    B --> C[annotateSites]
    C --> D[diffMethyl]
    D --> E[results / filterResults]
    E --> F[enrichMethylation]
    D --> G[plot_volcano / plot_heatmap]
    C --> H[plot_metagene / plot_tss_profile]
    A --> I[plot_coverage / plot_pca]
```

## Key design principles

- **Modification-type agnostic**: no hardcoded type checks; 6mA, 5mC, 4mC, and future types all work
- **mod_context as analysis unit**: differential testing groups by `mod_type x motif` (e.g., `6mA_GATC`), not just `mod_type`
- **GRanges-based alignment**: sites merge by `findOverlaps()` with mod_type/motif checks, never by string keys
- **Genome sizes from Seqinfo**: never hardcoded organism values
- **List-column annotations**: all feature associations preserved per site, never collapsed to nearest
- **Beta-scale effect sizes**: `dm_delta_beta` always on 0-1 scale, even when backends use M-values internally
- **Genome-wide multiple testing**: p-values corrected across all mod_contexts in a single call
- **No tidyverse**: base R, Bioconductor APIs, and explicit namespace calls only

## Language breakdown

The codebase is entirely R, with R Markdown vignettes and YAML configuration:

| Language | Files | Lines |
|----------|-------|-------|
| R source | 38 | 11,687 |
| R tests | 43 | 12,300 |
| R Markdown vignettes | 4 | ~35,000 (with outputs) |
| Rd documentation | 70 | generated |
| YAML workflows | 6 | ~310 |

The test-to-source ratio is approximately 1.08:1, indicating thorough test coverage relative to implementation.

## See also

- [commaData container](systems--comma-data) -- S4 class, constructor, and accessors
- [Parsers](systems--parsers) -- modkit, Dorado, and Megalodon import
- [Differential methylation](systems--differential-methylation) -- three statistical backends
- [Logging and error tracking](systems--logging) -- opt-in observability layer
- [Design decisions](background--design-decisions) -- rationale for architectural choices
