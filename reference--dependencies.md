# Dependencies

Active contributors: Carl Stone

## Purpose

This page lists the package dependencies declared in `DESCRIPTION` and the role each plays. `Imports` are required at install and load time; `Suggests` are optional and gate specific code paths that degrade gracefully when the package is absent.

## Platform

| Item | Value |
|---|---|
| R | `>= 4.3.0` (`Depends`) |
| CI | R 4.5 / Bioconductor 3.22 |
| biocViews | Sequencing, Epigenetics, Coverage, DifferentialMethylation, GenomeAnnotation, DataImport, Visualization |
| License | MIT + file LICENSE |

## Imports

| Package | Role |
|---|---|
| `BiocGenerics` | Provides generics such as `annotation()`, `start()`, `strand()` that commaKit defines methods for. |
| `GenomicRanges` | `GRanges` site ranges, `findOverlaps()` alignment, mcols handling. |
| `GenomeInfoDb` | `Seqinfo`, `seqlengths()`, `seqnames()`, genome size handling. |
| `IRanges` | `IRanges` ranges plus `CharacterList` / `IntegerList` / `NumericList` list-columns for annotation. |
| `S4Vectors` | `DataFrame`, `metadata()`, hit accessors (`queryHits`, `subjectHits`). |
| `SummarizedExperiment` | Base class for `commaData`; assay, rowRanges, and colData accessors. |
| `zoo` | `rollapply()` for sliding-window summaries. |
| `ggplot2` | Plotting layer for all `plot_*` functions. |
| `grDevices` | Color utilities (`col2rgb`, `hcl`, `rgb`) for plot helpers. |
| `methods` | S4 machinery (`setClass`, `setGeneric`, `setMethod`, `validObject`). |
| `stats` | Modeling and statistics (`glm`, `quasibinomial`, `model.matrix`, `loess`, `pt`). |
| `utils` | `read.table`, URL helpers, version lookup. |

## Suggests

Each suggested package enables a specific optional path. Functions check availability with `requireNamespace()` and error or fall back when it is missing.

| Package | Enables |
|---|---|
| `methylKit` | methylKit backend for `diffMethyl()`. |
| `limma` | limma backend for `diffMethyl()`. |
| `clusterProfiler` | Enrichment analysis in `enrichMethylation()`. |
| `KEGGREST` | KEGG term/gene lookups (`buildKEGGTermGene`, `buildKEGGGeneIDMap`). |
| `AnnotationDbi` | Gene/identifier mapping for enrichment. |
| `org.EcK12.eg.db` | E. coli K-12 annotation database used in enrichment examples. |
| `Rsamtools` | Reading Dorado BAM input. |
| `rtracklayer` | Importing GFF3/BED annotation files. |
| `BSgenome` | Genome sequence source for motif and genome handling. |
| `Biostrings` | DNA sequence handling and motif matching. |
| `patchwork` | Composing multi-panel plots. |
| `curl` | Sending captured error events to Sentry. |
| `DelayedArray` | Support for delayed/large assay matrices. |
| `scales` | Axis and legend scaling helpers for plots. |
| `tibble` | Tibble-friendly outputs. |
| `BiocStyle` | Bioconductor vignette styling. |
| `knitr` | Vignette engine (`VignetteBuilder`). |
| `rmarkdown` | Rendering R Markdown vignettes. |
| `testthat` (>= 3.0.0) | Unit testing (edition 3). |
| `lintr` | Static linting. |

## Related pages

- [Architecture](overview--architecture)
- [Configuration](reference--configuration)
- [Data models](reference--data-models)
