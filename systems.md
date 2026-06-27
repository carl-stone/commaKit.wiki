# Systems

commaKit is organized into internal subsystems that each handle a specific responsibility within the analysis pipeline. Every subsystem consumes and returns the central `commaData` container, making the pipeline a chain of transformations on a single object.

## Subsystem overview

| Subsystem | Responsibility | Key file(s) |
|---|---|---|
| [commaData container](systems--comma-data) | S4 class, constructor, accessors, validity | `R/commaData_class.R`, `R/commaData_constructor.R`, `R/accessors.R` |
| [Parsers](systems--parsers) | modkit, Dorado, and Megalodon data import | `R/parse_modkit.R`, `R/parse_dorado.R`, `R/parse_megalodon.R` |
| [Differential methylation](systems--differential-methylation) | Three statistical backends for DM testing | `R/diffMethyl.R`, `R/quasi_f.R`, `R/limma_wrapper.R`, `R/methylkit_wrapper.R` |
| Annotation | Map sites to genomic features via `findOverlaps()` | `R/annotateSites.R` |
| Enrichment | GO/KEGG ORA and GSEA with gene role semantics | `R/enrichment.R` |
| Assay and result layers | Named layer registries with provenance | `R/assay_layers.R`, `R/result_layers.R` |
| QC and diagnostics | Summary stats, coverage depth, variance, M-values | `R/coverage_analysis.R`, `R/m_values.R`, `R/methylome_summary.R` |
| Regional analysis | Sliding window and region summarization | `R/sliding_window.R`, `R/summarizeRegions.R` |
| Visualization | Eight `plot_*()` functions returning ggplot objects | `R/plot_*.R` |
| Export | BED file output | `R/writeBED.R` |
| Genome utilities | Seqinfo validation, circular chromosome detection | `R/genome_utils.R` |
| [Logging and error tracking](systems--logging) | Opt-in structured JSON logs and Sentry-style error capture | `R/logger.R` |

## Data flow

```mermaid
graph TD
    Parsers --> Constructor
    Constructor --> commaData
    commaData --> QC
    commaData --> Annotation
    commaData --> DifferentialMethylation
    DifferentialMethylation --> ResultLayers
    ResultLayers --> Results
    Annotation --> Enrichment
    DifferentialMethylation --> Enrichment
    commaData --> Plots
    DifferentialMethylation --> Plots
    commaData --> Export
```

## Key design constraints

- All subsystems preserve modification-type agnostic behavior (no hardcoded type checks).
- Differential methylation loops by `mod_context` (mod_type x motif), not just `mod_type`.
- Alignment uses `GenomicRanges::findOverlaps()` with mod_type/motif checks, never string keys.
- Genome sizes come from `Seqinfo`/`seqlengths()`, never hardcoded organism values.
- Raw evidence assays are immutable; derived layers are additive with provenance.
- Observability is opt-in: structured logging and error tracking are off by default and add no dependencies to normal runs.

## See also

- [Architecture](overview--architecture) -- system design with Mermaid diagrams
- [Data models](reference--data-models) -- commaData class schema
- [Design decisions](background--design-decisions) -- rationale for architectural choices
