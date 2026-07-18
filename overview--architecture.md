# Architecture

commaKit is a single R package built around one data container. Caller output is parsed and merged into a `commaData` object, and every analysis, QC, annotation, and plotting function accepts and returns that object or a tidy table derived from it. This page maps the major components and the data flow between them.

## The data container

`commaData` (`R/commaData_class.R`) extends `RangedSummarizedExperiment`. The design decision to build on `RangedSummarizedExperiment` (D-007) makes genomic operations idiomatic for Bioconductor users:

- **Rows** are 1-bp methylation sites in `rowRanges()`, a `GRanges`. Per-site metadata (`mod_type`, `motif`) lives in `mcols(rowRanges())`.
- **Columns** are samples in `colData()`, with at least `sample_name` and `replicate`.
- **Assays** hold matrices aligned to sites x samples: `methylation` (beta values in [0, 1], `NA` below coverage threshold) and `coverage` are required; `mod_counts`, `canonical_counts`, and `other_mod_counts` are count-aware layers when the caller provides them.
- **Metadata** (`metadata(object)`) stores the caller, minimum coverage, genome annotation, motif sites, assay-layer provenance, and differential methylation result layers.

`mod_context` is not stored. It is computed on demand from `mod_type` and `motif` as `paste(mod_type, motif, sep = "_")`, falling back to `mod_type` alone when motif is `NA` (D-011). See [The commaData object](primitives--commadata).

## Component map

```mermaid
graph TD
    subgraph Input
        MK[modkit pileup bedMethyl]
        DO[Dorado BAM MM/ML]
        MG[Megalodon legacy BED]
        GEN[genome FASTA / BSgenome / sizes]
        ANN[GFF3 / BED annotation]
    end
    subgraph Construction
        PARSE[parsers: parse_modkit / parse_dorado / parse_megalodon]
        CTOR[commaData constructor]
    end
    CD[(commaData object)]
    subgraph Analysis
        ANNO[annotateSites]
        DM[diffMethyl -> results / filterResults]
        ENR[enrichMethylation]
        QC[methylomeSummary / coverageDepth / mValues]
        REG[slidingWindow / summarizeRegions / writeBED]
    end
    subgraph Output
        PLOTS[plot_* ggplot functions]
        TABLES[tidy data.frames]
        BED[BED tracks]
    end

    MK --> PARSE
    DO --> PARSE
    MG --> PARSE
    PARSE --> CTOR
    GEN --> CTOR
    ANN --> CTOR
    CTOR --> CD
    CD --> ANNO --> CD
    CD --> DM
    DM --> ENR
    ANNO --> ENR
    CD --> QC
    CD --> REG
    DM --> PLOTS
    CD --> PLOTS
    QC --> TABLES
    REG --> BED
```

## Pipeline stages

1. **Construction.** `commaData()` (`R/commaData_constructor.R`) dispatches to a parser based on `caller`, applies the `min_coverage` filter, aligns per-sample sites by `GenomicRanges::findOverlaps()` plus `mod_type`/`motif` checks (never string keys, D-012), and assembles the assays, `rowRanges`, `colData`, and metadata. See [Data import](features--data-import).
2. **Annotation.** `annotateSites()` (`R/annotateSites.R`) maps sites to features from `loadAnnotation()`, storing all associations as list-columns (D-004). See [Annotation](features--annotation).
3. **Differential methylation.** `diffMethyl()` (`R/diffMethyl.R`) loops by `mod_context` (D-001), delegates to a statistical backend, corrects p-values genome-wide (D-003), and stores named result layers. See [Differential methylation](features--differential-methylation).
4. **Enrichment.** `enrichMethylation()` (`R/enrichment.R`) runs GO/KEGG over target or regulator genes associated with differentially methylated sites. See [Enrichment](features--enrichment).
5. **QC and diagnostics.** `methylomeSummary()`, `coverageDepth()`, `varianceByDepth()`, and `mValues()` summarize distributions and depth. See [QC and diagnostics](features--qc-diagnostics).
6. **Regional analysis and export.** `slidingWindow()`, `summarizeRegions()`, and `writeBED()` aggregate and export. See [Regional analysis and export](features--regional-analysis).
7. **Visualization.** Eight `plot_*` functions return ggplot objects. See [Visualization](features--visualization).

## Cross-cutting design principles

- **Modification-type agnostic** (D-008): no `if (mod_type == "6mA")` special cases. `modTypes(object)` returns what is present.
- **Genome size from `Seqinfo`** (D-009): chromosome lengths always come from `seqlengths(object)`, never hardcoded.
- **Layered, additive assays and results** (D-013, D-014): raw layers stay immutable, derived layers and result runs are added under explicit names with provenance. See [Assay layers](primitives--assay-layers) and [Result layers](primitives--result-layers).
- **Alignment by genomic position** (D-012): the assay matrices are never the alignment authority; `site_key` is a display label only.

## Statistical layering

```mermaid
graph LR
    CD[(commaData)] -->|per mod_context| BACKEND{backend}
    BACKEND -->|methylkit| MK[methylKit wrapper]
    BACKEND -->|limma| LM[limma on M-values]
    BACKEND -->|quasi_f / beta_binomial| QF[quasibinomial GLM]
    MK --> PADJ[genome-wide p.adjust -> dm_padj]
    LM --> PADJ
    QF --> PADJ
    PADJ --> RL[named result layer + dm_* mirror]
```

`dm_delta_beta` is always reported on the beta scale (D-002), and `dm_padj` is commaKit's backend-independent adjusted p-value regardless of which backend ran (D-015). See [Statistical backends](features--differential-methylation--backends).

## Where things live

| Concern | Files |
|---|---|
| Class, validity, show | `R/commaData_class.R` |
| Constructor and merging | `R/commaData_constructor.R`, `R/genome_utils.R` |
| Accessors and filtering | `R/accessors.R` |
| Assay / result layer registries | `R/assay_layers.R`, `R/result_layers.R` |
| Parsers | `R/parse_modkit.R`, `R/parse_dorado.R`, `R/parse_megalodon.R` |
| Annotation | `R/annotateSites.R`, `R/load_annotation.R`, `R/find_motif_sites.R` |
| Differential methylation | `R/diffMethyl.R`, `R/diffMethyl_helpers.R`, `R/quasi_f.R`, `R/limma_wrapper.R`, `R/methylkit_wrapper.R`, `R/results_methods.R` |
| Enrichment | `R/enrichment.R` |
| QC / regional | `R/methylome_summary.R`, `R/coverage_analysis.R`, `R/m_values.R`, `R/sliding_window.R`, `R/summarizeRegions.R`, `R/writeBED.R` |
| Plots | `R/plot_*.R`, `R/plot_helpers.R` |
| Error tracking / logging | `R/logger.R` |
