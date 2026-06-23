# Glossary

## Domain terms

**6mA**: N6-methyladenine. A DNA base modification where a methyl group is added to the sixth position of adenine. Common in bacteria, often associated with restriction-modification systems and Dam methyltransferase.

**5mC**: 5-methylcytosine. A DNA base modification where a methyl group is added to the fifth position of cytosine. Common at CpG sites in eukaryotes but also found in bacteria.

**4mC**: N4-methylcytosine. A DNA base modification found primarily in bacteria.

**Beta value**: The proportion of reads called as methylated at a given site, ranging from 0 to 1. A beta of 0.8 means 80% of reads show the modification.

**M-value**: The log2 ratio of methylated to unmethylated read counts, `log2((M + a) / (U + a))`, where `a` is a pseudocount (default 0.5). M-values are variance-stabilized relative to beta values and better suited for distance-based analyses like PCA.

**Delta beta (dm_delta_beta)**: The effect size for differential methylation. Computed as mean beta in treatment minus mean beta in reference. Positive values indicate hypermethylation in treatment. Always reported on the 0-1 beta scale.

**Oxford Nanopore sequencing**: A long-read sequencing technology that detects DNA base modifications directly from changes in electrical signal as DNA passes through a nanopore.

**Methylome**: The complete set of methylation states across a genome.

## Package-specific terms

**commaData**: The central S4 data container in commaKit. Extends `RangedSummarizedExperiment`. Stores methylation sites as rows (1-bp GRanges), samples as columns, and quantitative data in assay matrices.

**mod_type**: The chemical modification type of a site. Valid values: `6mA`, `5mC`, `4mC`. Stored as a factor in `mcols(rowRanges(object))`.

**motif**: The sequence context of a methylation site, such as `GATC` or `CCWGG`. Extracted from the modkit `mod_code` field. `NA` for Dorado and Megalodon callers.

**mod_context**: The combination of modification type and motif, computed as `paste(mod_type, motif, sep = "_")` (e.g., `6mA_GATC`). Falls back to just `mod_type` when motif is `NA`. This is the primary grouping unit for differential methylation analysis.

**site_key**: A human-readable display label for a methylation site, formatted as `chrom:position:strand:mod_type:motif` (e.g., `chr1:512:+:6mA:GATC`). This is a computed display column, not an alignment key.

**site**: A 1-bp genomic position represented by a commaKit row after caller evidence has been mapped and aggregated. Distinct from a read position (a base offset within a sequencing read).

**Assay layer**: A named assay matrix stored in a `commaData` object with provenance metadata (type, source, parent assays, method, timestamp). Raw evidence assays are immutable by convention; derived transformations are added as new named layers.

**Result layer**: A named differential methylation result set stored in `metadata(object)$diffMethyl_results`. Each `diffMethyl()` run can create a named layer. The active/default layer is mirrored into bare `dm_*` columns in `rowData` for backward compatibility.

**modkit pileup**: The primary input format for commaKit. A bedMethyl file produced by `modkit pileup` that contains per-site modification counts. Authoritative count fields: `Nvalid_cov`, `Nmod`, `Ncanonical`, `Nother_mod`.

**Dorado BAM**: An alternative input format. Dorado-aligned BAM files with MM/ML base modification tags. Can contain 6mA, 5mC, and 4mC in one file. Motif is `NA` for Dorado input.

**Megalodon**: A legacy methylation caller. Requires explicit `mod_type` specification. Supported for backward compatibility with existing datasets.

**target gene**: In enrichment analysis, a gene whose body overlaps a differentially methylated site. Methylation may affect the gene's expression.

**regulator gene**: In enrichment analysis, a gene whose product binds near a differentially methylated site. Methylation may affect protein binding.

## Caller count fields

| Field | Meaning |
|-------|---------|
| `Nvalid_cov` | Valid coverage (total reads with valid base calls) |
| `Nmod` | Reads called as the target modification |
| `Ncanonical` | Reads called canonical (unmodified) |
| `Nother_mod` | Reads called as a non-target modification |

Coverage is the sum: `Nmod + Ncanonical + Nother_mod`. Beta is `Nmod / Nvalid_cov`.

## See also

- [Architecture](overview--architecture) -- how these concepts fit together
- [commaData container](systems--comma-data) -- S4 class details
- [Design decisions](background--design-decisions) -- why these terms were chosen
