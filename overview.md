# commaKit package overview

commaKit (Comparative Microbial Methylomics Analysis Kit) is an R/Bioconductor package for genome-wide analysis of bacterial DNA methylation from Oxford Nanopore sequencing data. It accepts output from three methylation callers (modkit, Dorado, Megalodon), supports 6mA, 5mC, and 4mC modifications in a single unified container, and covers the full workflow from raw files through quality control, site annotation, differential methylation testing, enrichment analysis, and publication-quality visualization.

## What it does

Bacterial DNA methylation plays a role in gene regulation, restriction-modification systems, and epigenetic inheritance. Oxford Nanopore sequencing can detect base modifications directly from the raw signal, but the downstream analysis tooling for bacterial methylomes has been limited. commaKit fills this gap by providing:

- A unified data container (`commaData`) that stores multiple modification types, coverage, and sample metadata together
- Three statistical backends for differential methylation testing (methylKit, limma, quasi-binomial F-test)
- Genome annotation with list-column storage that preserves all feature associations per site
- GO and KEGG enrichment analysis with target/regulator gene role semantics
- Eight visualization functions covering QC, genome tracks, metagene profiles, volcano plots, and heatmaps

## Who uses it

Researchers analyzing bacterial methylation from Oxford Nanopore data, particularly those working with non-model organisms where modification types and motifs may not be known in advance. The package is modification-type agnostic and compatible with any monoploid genome.

## Quick links

- [Architecture](overview--architecture) -- system design, data container, and pipeline overview
- [Getting started](overview--getting-started) -- installation, prerequisites, and first analysis
- [Glossary](overview--glossary) -- domain vocabulary and package-specific terms
- [Codebase statistics](by-the-numbers) -- quantitative snapshot of the repo
- [History](lore) -- timeline from CoMMA to commaKit
- [Systems](systems) -- internal subsystem documentation
- [Analysis workflow](features--analysis-workflow) -- end-to-end user workflow
