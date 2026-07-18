# Glossary

Project-specific vocabulary used across commaKit source, tests, and docs. Terms
are grouped by area. The canonical language reference is the repository
`CONTEXT.md`; this page mirrors and extends it for wiki readers.

## Data model

- **commaData**: the central S4 object, extending `RangedSummarizedExperiment`.
  Rows are methylation sites, columns are samples. See
  [commaData](primitives--commadata).
- **site**: a 1-bp reference genomic position represented by a `commaData` row
  after caller evidence has been mapped and aggregated. Not a read offset.
- **read position**: a base offset within an individual sequencing read before
  or during alignment. May fail to map to any reference site (for example when
  inserted or soft-clipped). Distinct from a site.
- **modified-base call**: caller evidence that a read position carries a base
  modification, usually with probability or count support. Becomes site
  evidence only after mapping to a reference site.
- **mod_type**: the chemical modification. Valid values are `6mA`, `5mC`, `4mC`.
  Stored as a factor.
- **motif**: the sequence context of a site, such as `GATC` or `CCWGG`. May be
  `NA` for callers without motif context (Dorado, Megalodon).
- **mod_context**: computed as `paste(mod_type, motif, sep = "_")`, for example
  `6mA_GATC`. Falls back to `mod_type` when motif is `NA`. Derived on demand,
  not stored.
- **site_key**: a human-readable display label of the form
  `chrom:position:strand:mod_type:motif`, for example `chr1:512:+:6mA:GATC`. A
  display label only, never an alignment key.
- **assay layer**: a named matrix (sites x samples) with provenance. Raw layers
  (`methylation`, `coverage`, count assays) are immutable; derived layers are
  additive. See [Assay layers](primitives--assay-layers).
- **result layer**: a named `diffMethyl()` run stored in metadata, with the
  active run mirrored to bare `dm_*` columns. See
  [Result layers](primitives--result-layers).

## Input and parsing

- **modkit bedMethyl input**: a modkit `pileup` bedMethyl file accepted by the
  modkit parser. Strictly tab-delimited. Distinct from generic BED.
- **modkit count fields**: the authoritative modkit values for coverage and
  beta: `Nvalid_cov`, `Nmod`, `Ncanonical`, `Nother_mod`. `fraction_modified`
  is derived and is not the source of truth.
- **caller**: the upstream methylation caller (`modkit`, `dorado`, or
  `megalodon`), stored in metadata and read with `caller(object)`.

## Analysis and statistics

- **beta value**: proportion of reads called methylated at a site, in `[0, 1]`.
  `NA` below the coverage threshold.
- **M-value**: variance-stabilized log2 ratio of modified to unmodified reads,
  used internally by `plot_pca()`. See [QC and diagnostics](features--qc-diagnostics).
- **delta_beta (`dm_delta_beta`)**: effect size on the beta scale, treatment
  mean beta minus reference mean beta.
- **commaKit adjusted p-value (`dm_padj`)**: the backend-independent
  multiple-testing-adjusted p-value for a `diffMethyl()` result, covering the
  full testing family in that call. Not a backend q-value.
- **backend differential statistic**: a statistic produced by a backend that
  commaKit may preserve as backend-specific evidence, for example
  `dm_methylkit_qvalue`. Does not define commaKit's shared result columns.
- **gene_role**: in enrichment, whether a gene is a `target` (DM site overlaps
  its body) or a `regulator` (its product binds near DM sites). See
  [Enrichment](features--enrichment).

## Repository and process

- **durable knowledge**: repository documentation future agents use as current
  project memory, including `dev/knowledge/`, `CONTEXT.md`, and ADRs. Changes in
  the same branch as the code that makes it stale.
- **ADR**: architectural decision record. commaKit records design decisions in
  `dev/knowledge/design-decisions.md`; see [Design decisions](background--design-decisions).
