# Features

Active contributors: Carl Stone

commaKit covers the full genome-wide bacterial methylation workflow, from raw caller output to annotated differential methylation results, enrichment, and figures. Every capability reads from and writes to the central `commaData` object (`R/commaData_class.R`), so the features compose into a single pipeline rather than a set of disconnected scripts.

## The seven capabilities

The package groups its exported functions into seven analysis capabilities. They run in roughly the order shown below, though quality control and visualization can be revisited at any point.

```mermaid
graph LR
    DI[Data import] --> QC[Quality control]
    QC --> SA[Site annotation]
    SA --> DM[Differential methylation]
    DM --> EA[Enrichment analysis]
    DM --> VIZ[Visualization]
    SA --> RA[Regional analysis and export]
    QC --> VIZ
    EA --> VIZ
    RA --> VIZ
```

Import builds the `commaData` object by parsing and merging per-sample caller files. Quality control inspects coverage and methylation distributions before any statistical testing. Site annotation associates each methylation site with nearby genomic features. Differential methylation tests each `mod_context` group for changes between conditions, with genome-wide multiple-testing correction. Enrichment analysis tests whether differentially methylated sites concentrate in particular feature classes or pathways. Visualization renders QC, genome-track, and results figures as ggplot objects. Regional analysis and export summarize methylation over windows or regions and write results out for downstream use.

## Sub-pages

| Capability | Page | Primary source files |
|---|---|---|
| Data import | [Data import](features--data-import) | `R/commaData_constructor.R`, `R/parse_modkit.R`, `R/parse_dorado.R`, `R/parse_megalodon.R` |
| Quality control | [Quality control](features--quality-control) | `R/methylome_summary.R`, `R/coverage_analysis.R`, `R/m_values.R` |
| Site annotation | [Site annotation](features--site-annotation) | `R/annotateSites.R`, `R/load_annotation.R`, `R/find_motif_sites.R` |
| Differential methylation | [Differential methylation](features--differential-methylation) | `R/diffMethyl.R`, `R/quasi_f.R`, `R/limma_wrapper.R`, `R/methylkit_wrapper.R`, `R/multiple_testing.R` |
| Enrichment analysis | [Enrichment analysis](features--enrichment-analysis) | `R/enrichment.R` |
| Visualization | [Visualization](features--visualization) | `R/plot_coverage.R`, `R/plot_distribution.R`, `R/plot_pca.R`, `R/plot_volcano.R`, `R/plot_heatmap.R` |
| Regional analysis and export | [Regional analysis and export](features--regional-analysis-and-export) | `R/sliding_window.R`, `R/summarizeRegions.R` |

## Integration points

All capabilities share two contracts that the [Architecture](overview--architecture) page describes in full. First, sites are aligned by genomic position plus `mod_type` and `motif`, never by display strings (see [Sites and mod_context](primitives--sites-and-mod-context)). Second, analyses loop by `mod_context` (for example `6mA_GATC`) and correct p-values genome-wide across every context tested in a call. The object that ties everything together is documented on the [commaData](primitives--commadata) page, and the full list of constructor and function arguments lives in [Configuration](reference--configuration).

## Key source files

| File | Role |
|---|---|
| `R/commaData_class.R` | Defines the `commaData` S4 class that every capability consumes |
| `R/commaData_constructor.R` | Entry point for the import capability |
| `R/diffMethyl.R` | Orchestrates the differential methylation capability |
| `R/enrichment.R` | Enrichment testing over annotated results |

## Entry points for modification

To add a new analysis capability, follow the pattern used by the QC and analysis files: accept a `commaData` object, apply site filters with the shared `mod_type`/`motif`/`mod_context` arguments, and return a tidy `data.frame` or a `commaData` with a new result layer. Wire the new page into this index table and into the source map on the [Architecture](overview--architecture) page so the documentation graph stays connected.
