# Glossary

Project-specific vocabulary used across commaKit's source, tests, and documentation. Some terms have an explicit "avoid" alias drawn from the repository's own `CONTEXT.md` glossary.

## Data model terms

**commaData**: The central S4 class, extending `RangedSummarizedExperiment`. Rows are sites, columns are samples. Constructed and returned by nearly every function. See [commaData](primitives--commadata).

**site**: A 1-bp reference/genomic position represented by one `commaData` row after caller evidence has been mapped and aggregated. Do not use "site" for an unmapped base offset within a read. *Avoid:* read offset, raw base call.

**read position**: A base offset within an individual sequencing read, before or during alignment. A read position may fail to map to any reference site (for example when inserted or soft-clipped). *Avoid:* genomic site.

**modified-base call**: Caller evidence that a read position carries a base modification, usually with probability or count support. Becomes site evidence only after mapping to a reference site. *Avoid:* site.

**beta value**: Proportion of reads called methylated at a site, range 0-1. Stored in the `methylation` assay; below-threshold sites are `NA`. Effect sizes (`dm_delta_beta`) are always reported on this scale.

**M-value**: `log2((M + alpha) / (U + alpha))`, a variance-stabilized transform of beta values used internally by PCA and the limma backend. Computed by `mValues()`.

## Modification terms

**mod_type**: The chemical modification. Valid values are `6mA`, `5mC`, `4mC`. Stored as a factor in `mcols(rowRanges())`.

**motif**: The sequence context of a site, such as `GATC` or `CCWGG`. Extracted from the modkit `mod_code` field; `NA` for Dorado and Megalodon callers.

**mod_context**: `paste(mod_type, motif, sep = "_")`, for example `6mA_GATC`. Falls back to `mod_type` alone when motif is `NA` (never `6mA_NA`). Computed on demand by `modContexts()`, not stored as a column. Analyses loop by `mod_context`, not `mod_type`.

**site_key**: A human-readable display label with colon-separated fields, for example `chr_sim:50176:+:6mA:GATC`. A display string only, never an alignment key.

## Input terms

**modkit pileup bedMethyl**: The primary input format, produced by Oxford Nanopore's modkit `pileup`. Parsed by `R/parse_modkit.R`. *Avoid:* modkit TSV, generic BED.

**modkit count fields**: The authoritative modkit values for coverage and beta: `Nvalid_cov`, `Nmod`, `Ncanonical`, `Nother_mod`. `fraction_modified` is derived and must not override them. *Avoid:* modkit fraction as source of truth.

**Dorado**: A basecaller whose aligned BAM carries MM/ML base-modification tags. Parsed by `R/parse_dorado.R`; can hold 6mA, 5mC, and 4mC in one file.

**Megalodon**: A legacy per-read caller. Parsed by `R/parse_megalodon.R`; requires an explicit `mod_type` because the format cannot infer it.

## Analysis terms

**assay layer**: A named assay matrix plus provenance, tracked in a small registry in `metadata()`. Raw layers stay immutable; derived layers are added under explicit names. See [assay layers](primitives--assay-layers).

**result layer**: A named differential-methylation run stored in `metadata()$diffMethyl_results`, with the active run mirrored into bare `dm_*` columns for backward compatibility. See [result layers](primitives--result-layers).

**target gene**: A gene whose body overlaps a differentially methylated site. The default `gene_role` in enrichment.

**regulator gene**: A gene whose product binds near a differentially methylated site (for example a sigma factor). A distinct `gene_role` with its own background universe.

**ORA / GSEA**: Over-representation analysis and gene set enrichment analysis, the two enrichment methods exposed by `enrichMethylation()`.

## Project / process terms

**durable knowledge**: Repository documentation that future contributors treat as current project memory: `dev/knowledge/`, `CONTEXT.md`, and ADRs. Changes in the same branch as the code that makes it stale. *Avoid:* stale project notes, separate cleanup later.

**Schema v2**: The data-model migration (the `0.2.0` baseline) that moved genomic positions into `rowRanges()`, derives `mod_context` on demand, and stores caller/coverage metadata in `metadata()`. See [migration context](background--migration-context).

**commaKit Symphony**: The Linear project that serves as the steward queue for maintainer-facing work and agent dispatch. GitHub PRs remain the code integration surface.
