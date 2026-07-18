# commaKit

commaKit (Comparative Microbial Methylomics Analysis Kit) is an R/Bioconductor-style package for comparative analysis of bacterial DNA methylation from Oxford Nanopore sequencing data. It reads per-sample methylation evidence, builds a single `commaData` object, and supports quality control, annotation, differential methylation testing, region summaries, enrichment, export, and visualization for 6mA, 5mC, and 4mC methylation in monoploid microbial genomes.

## What the package does

Nanopore methylation callers report rich modified-base evidence, but downstream analysis usually leaves users to reconcile caller-specific formats, coverage filters, genome coordinates, methylation contexts, sample metadata, and statistics by hand. commaKit provides one R-native container and a coherent workflow:

- import modkit pileup, Dorado BAM, or Megalodon output into a single `commaData` object;
- keep raw methylation and count evidence together with genomic ranges and sample metadata;
- analyze methylation by modification context, such as `6mA_GATC` or `5mC_CCWGG`;
- test for differential methylation with methylKit, limma, or a native quasi-binomial backend;
- annotate methylation sites to genes or other genomic features;
- summarize sites over regions and export BED-compatible tracks;
- visualize coverage, beta distributions, PCA, genome tracks, metagene/TSS profiles, volcano plots, and heatmaps.

The package targets bacterial and archaeal genomes, where methylation is often motif-associated, strand-aware, and close to fully methylated or unmethylated at individual sites.

## Who uses it

Microbial epigenetics researchers analyzing genome-wide methylation across conditions, typically comparing control vs treatment groups of Nanopore samples. commaKit is under active development and is not yet on Bioconductor; it installs from GitHub.

## The central object

Everything flows through `commaData`, an S4 class that extends `RangedSummarizedExperiment` (`R/commaData_class.R`):

- rows are 1-bp genomic methylation sites stored in `rowRanges()`;
- columns are samples stored in `colData()`;
- assays store methylation beta values, coverage, and count evidence;
- site metadata carries `mod_type` and `motif`, and `mod_context` is derived on demand.

```
class: commaData
sites: 588 | samples: 6
mod types: 5mC, 6mA
motifs: CCWGG, GATC
mod contexts: 5mC_CCWGG, 6mA_GATC
conditions: control, treatment
genome: 1 chromosome (100,000 bp total)
annotation: 5 features
motif sites: none
caller: modkit
min_coverage: 5
```

## Quick links

- [Architecture](overview--architecture) — data model and end-to-end flow.
- [Getting started](overview--getting-started) — install, example data, first analysis.
- [Glossary](overview--glossary) — project-specific vocabulary.
- [The commaData object](primitives--commadata) — the S4 class in detail.
- [Data import](features--data-import) — parsing caller output.
- [Differential methylation](features--differential-methylation) — the core analysis.
- [How to contribute](how-to-contribute) — development workflow and validation.

## Project facts

| Field | Value |
|---|---|
| Package | `commaKit` |
| Version | `0.2.0` (development baseline) |
| Language | R (>= 4.3.0), Bioconductor style, CI pinned to R 4.5 |
| License | MIT |
| GitHub | [carl-stone/commaKit](https://github.com/carl-stone/commaKit) |
| Primary input | modkit pileup bedMethyl |
| Distribution | GitHub only; not yet on Bioconductor |
| Previous names | comma, CoMMA |
