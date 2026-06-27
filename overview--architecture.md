# Architecture

commaKit is organized around a single S4 data container, `commaData`, that every function consumes and (where it makes sense) returns. The package has no servers, daemons, or background jobs. It is a library: users call exported functions in an R session, and data moves through the `commaData` object from import to results.

## The central object

`commaData` extends `RangedSummarizedExperiment` (`R/commaData_class.R`). The choice of `RangedSummarizedExperiment` over plain `SummarizedExperiment` is deliberate: genomic positions live in `rowRanges()` as 1-bp `GRanges`, which enables native `findOverlaps()`-based operations for annotation and merging.

```mermaid
graph TD
    subgraph commaData
        RR["rowRanges(), 1-bp GRanges, one per site"]
        MC["mcols(rowRanges), mod_type, motif"]
        A["assays, methylation, coverage, mod_counts,<br/>canonical_counts, other_mod_counts"]
        CDcol["colData(), sample_name, replicate, condition"]
        MD["metadata(), caller, min_coverage, annotation,<br/>motifSites, assay layers, result layers"]
        SI["Seqinfo, genome sizes, circular flags"]
    end
    RR --> MC
    RR --> SI
```

| Location | Holds | Accessor |
|---|---|---|
| `rowRanges()` | One 1-bp `GRanges` per site | `siteInfo()` (flattened) |
| `mcols(rowRanges())` | `mod_type` (factor), `motif` (character or `NA`) | `modTypes()`, `motifs()`, `modContexts()` |
| `assays` | `methylation`, `coverage`, `mod_counts`, `canonical_counts`, `other_mod_counts` | `methylation()`, `siteCoverage()`, `modCounts()`, `canonicalCounts()`, `otherModCounts()` |
| `colData()` | Per-sample metadata | `sampleInfo()` |
| `Seqinfo` | Chromosome sizes, circularity | `genomeSizes()`, `seqlengths()` |
| `metadata()` | `caller`, `min_coverage`, annotation, motif sites, assay/result layer registries | `caller()`, `minCoverage()`, `annotation()`, `motifSites()`, `assayLayers()`, `resultLayers()` |

For the full breakdown of the object, see [commaData](primitives--commadata). For the assay and result layer registries, see [assay layers](primitives--assay-layers) and [result layers](primitives--result-layers).

## Source organization

The `R/` directory groups files by role. The `Collate` field in `DESCRIPTION` fixes the load order so class definitions and registries are available before the functions that depend on them.

```mermaid
graph TD
    Class["Core: commaData_class.R,<br/>commaData_constructor.R, accessors.R"]
    Layers["Registries: assay_layers.R,<br/>result_layers.R"]
    Parsers["Parsers: parse_modkit.R,<br/>parse_dorado.R, parse_megalodon.R"]
    Analysis["Analysis: diffMethyl.R, quasi_f.R,<br/>limma_wrapper.R, methylkit_wrapper.R,<br/>multiple_testing.R, results_methods.R"]
    Annot["Annotation: annotateSites.R,<br/>load_annotation.R, find_motif_sites.R"]
    Enrich["Enrichment: enrichment.R"]
    QC["QC/diagnostics: coverage_analysis.R,<br/>m_values.R, methylome_summary.R,<br/>sliding_window.R, summarizeRegions.R"]
    Plots["Plots: plot_*.R (eight functions)"]
    Infra["Infra: logger.R, genome_utils.R"]

    Parsers -->|feed| Class
    Class --> Layers
    Class --> Analysis
    Class --> Annot
    Annot --> Enrich
    Analysis --> Enrich
    Class --> QC
    Class --> Plots
    Infra -.-> Class
    Infra -.-> Parsers
```

| Group | Files | Wiki page |
|---|---|---|
| Core class and accessors | `R/commaData_class.R`, `R/commaData_constructor.R`, `R/accessors.R` | [commaData](primitives--commadata) |
| Layer registries | `R/assay_layers.R`, `R/result_layers.R` | [assay layers](primitives--assay-layers), [result layers](primitives--result-layers) |
| Parsers | `R/parse_modkit.R`, `R/parse_dorado.R`, `R/parse_megalodon.R` | [Data import](features--data-import) |
| Differential methylation | `R/diffMethyl.R`, `R/quasi_f.R`, `R/limma_wrapper.R`, `R/methylkit_wrapper.R`, `R/multiple_testing.R`, `R/results_methods.R` | [Differential methylation](features--differential-methylation) |
| Annotation | `R/annotateSites.R`, `R/load_annotation.R`, `R/find_motif_sites.R` | [Site annotation](features--site-annotation) |
| Enrichment | `R/enrichment.R` | [Enrichment analysis](features--enrichment-analysis) |
| QC and diagnostics | `R/coverage_analysis.R`, `R/m_values.R`, `R/methylome_summary.R`, `R/sliding_window.R`, `R/summarizeRegions.R` | [Quality control](features--quality-control), [Regional analysis and export](features--regional-analysis-and-export) |
| Plots | `R/plot_coverage.R`, `R/plot_distribution.R`, `R/plot_pca.R`, `R/plot_genome_track.R`, `R/plot_metagene.R`, `R/plot_tss_profile.R`, `R/plot_volcano.R`, `R/plot_heatmap.R`, `R/plot_helpers.R` | [Visualization](features--visualization) |
| Infrastructure | `R/logger.R`, `R/genome_utils.R` | [Patterns and conventions](how-to-contribute--patterns-and-conventions) |

## Data flow through the pipeline

```mermaid
graph LR
    subgraph Import
        F[per-sample files] --> P[parser]
        P --> Merge["findOverlaps merge<br/>by position + mod_type + motif"]
        Merge --> CD[commaData]
    end
    subgraph Analyze
        CD --> AS[annotateSites]
        AS --> DM[diffMethyl per mod_context]
        DM --> RL[result layer + dm_* mirror]
    end
    subgraph Report
        RL --> R[results / filterResults]
        R --> EN[enrichMethylation]
        R --> PL[plot_volcano / plot_heatmap]
    end
```

Two contracts hold this flow together:

1. **Alignment is by genomic position, never by string keys.** The constructor merges per-sample data with `GenomicRanges::findOverlaps()` plus explicit `mod_type`/`motif` checks. `site_key` (for example `chr_sim:50176:+:6mA:GATC`) is a display label only, not an alignment key. See [design decision D-012](background--design-decisions).
2. **Analysis loops by `mod_context`, and multiple-testing correction is genome-wide.** `diffMethyl()` tests each `mod_context` group separately but corrects all p-values together across every context tested in one call. See [Differential methylation](features--differential-methylation).

## External building blocks

commaKit imports a small set of Bioconductor and base packages and treats heavier statistical and annotation backends as optional suggests.

```mermaid
graph TD
    commaKit --> SE[SummarizedExperiment]
    commaKit --> GR[GenomicRanges]
    commaKit --> GI[GenomeInfoDb]
    commaKit --> IR[IRanges]
    commaKit --> S4[S4Vectors]
    commaKit --> GG[ggplot2]
    commaKit --> zoo[zoo]
    commaKit -.optional.-> mk[methylKit]
    commaKit -.optional.-> lim[limma]
    commaKit -.optional.-> cp[clusterProfiler]
    commaKit -.optional.-> rs[Rsamtools]
    commaKit -.optional.-> rt[rtracklayer]
    commaKit -.optional.-> bs[BSgenome / Biostrings]
```

Required `Imports` cover the data model (`SummarizedExperiment`, `GenomicRanges`, `GenomeInfoDb`, `IRanges`, `S4Vectors`, `BiocGenerics`), plotting (`ggplot2`, `grDevices`), and rolling-window math (`zoo`). Statistical backends (`methylKit`, `limma`), enrichment (`clusterProfiler`, `KEGGREST`, `AnnotationDbi`), and parsers for BAM/GFF (`Rsamtools`, `rtracklayer`, `BSgenome`, `Biostrings`) are `Suggests`, loaded only when the relevant code path runs. See [dependencies](reference--dependencies) for the full list.

## Where to start reading code

- To understand the object: `R/commaData_class.R` (validity rules and `show()`) then `R/accessors.R`.
- To understand import: `R/commaData_constructor.R` then `R/parse_modkit.R`.
- To understand analysis: `R/diffMethyl.R` then one backend such as `R/quasi_f.R`.
