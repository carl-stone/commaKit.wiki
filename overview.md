# commaKit

commaKit (Comparative Microbial Methylomics Analysis Kit) is an R/Bioconductor package for genome-wide analysis of bacterial DNA methylation from Oxford Nanopore sequencing data. It reads output from the modkit, Dorado, and Megalodon callers, holds 6mA, 5mC, and 4mC modifications together in one container, and covers the full workflow from raw files through quality control, site annotation, differential methylation testing, enrichment analysis, and publication-quality plots.

## What the package does

A methylation experiment in commaKit starts with per-sample caller output and ends with annotated, statistically tested, plotted results. Everything flows through one S4 object, `commaData`, which extends Bioconductor's `RangedSummarizedExperiment`. Rows are 1-bp genomic sites, columns are samples, and methylation beta values, read coverage, and per-base-call counts live in named assay matrices.

The package is deliberately **modification-type agnostic**: there are no special cases for 6mA versus 5mC. Every analysis function accepts a `mod_type` (or `mod_context`) argument, and the default behavior runs each modification context independently so biologically distinct signals (for example 6mA at GATC versus 6mA at ACCACC) never get pooled.

## Who uses it

The audience is researchers studying bacterial epigenetics who have Oxford Nanopore reads basecalled with modification tags. A typical user has three control replicates and three treatment replicates, wants to know which sites change methylation between conditions, and wants the answer expressed in interpretable methylation percentages with genome-wide multiple-testing correction.

## The workflow at a glance

```mermaid
graph LR
    Files[modkit / Dorado / Megalodon files] -->|commaData| CD[commaData object]
    CD -->|methylomeSummary, plot_*| QC[Quality control]
    CD -->|annotateSites| Ann[Annotated sites]
    Ann -->|diffMethyl| DM[Differential methylation]
    DM -->|results, filterResults| Res[Result table]
    Res -->|enrichMethylation| Enr[GO / KEGG enrichment]
    Res -->|plot_volcano, plot_heatmap| Viz[Plots]
```

| Step | Function(s) | Wiki page |
|---|---|---|
| Load data | `commaData()` | [Data import](features--data-import) |
| Quality control | `methylomeSummary()`, `coverageDepth()`, `plot_pca()` | [Quality control](features--quality-control) |
| Annotate sites | `annotateSites()`, `loadAnnotation()` | [Site annotation](features--site-annotation) |
| Differential methylation | `diffMethyl()`, `results()`, `filterResults()` | [Differential methylation](features--differential-methylation) |
| Enrichment | `enrichMethylation()`, KEGG builders | [Enrichment analysis](features--enrichment-analysis) |
| Visualization | eight `plot_*()` functions | [Visualization](features--visualization) |
| Regional / export | `slidingWindow()`, `summarizeRegions()`, `writeBED()` | [Regional analysis and export](features--regional-analysis-and-export) |

## Quick links

- New to the codebase? Read the [architecture overview](overview--architecture) and [getting started](overview--getting-started).
- Want the vocabulary? See the [glossary](overview--glossary).
- Curious about the central object? See [commaData](primitives--commadata).
- Want to contribute? Start at [how to contribute](how-to-contribute).
- Why is it built this way? See [design decisions](background--design-decisions).

## Project facts

| Field | Value |
|---|---|
| Package | `commaKit` |
| Version | `0.2.0` |
| Language | R (>= 4.3.0), Bioconductor style, CI pinned to R 4.5 / Bioconductor 3.22 |
| License | MIT |
| Repository | [carl-stone/commaKit](https://github.com/carl-stone/commaKit) |
| Core object | `commaData`, an S4 class extending `RangedSummarizedExperiment` |
| Maintainer | Carl Stone |

commaKit was previously developed under the names CoMMA and comma. See [lore](lore) for the full history.
