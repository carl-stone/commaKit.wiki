# Enrichment analysis

`enrichMethylation()` maps per-site differential methylation statistics up to the gene level and runs GO and KEGG enrichment via the `clusterProfiler` package. It supports both over-representation analysis (ORA) and gene set enrichment analysis (GSEA), distinguishes target genes from regulator genes, and offers a fully offline KEGG path through `buildKEGGTermGene()` and `buildKEGGGeneIDMap()`.

## Purpose

Bacterial DNA methylation studies produce thousands of differentially methylated sites, but the biological question is usually which genes or pathways are affected. `enrichMethylation()` bridges that gap by exploding per-site annotation list-columns into a site-by-gene table, computing per-gene scores from `dm_padj` and `dm_delta_beta`, and delegating the statistical enrichment to `clusterProfiler::enrichGO`, `enrichKEGG`, `enricher`, `gseGO`, `gseKEGG`, and `GSEA`. A pair of KEGG helper functions (`buildKEGGTermGene()`, `buildKEGGGeneIDMap()`) retrieve all pathway-gene associations and ID mappings in a small number of bulk API calls, cache them to RDS, and translate KEGG-internal IDs to the gene symbols used in your GFF3 annotation so enrichment runs entirely offline.

## Key abstractions

| Abstraction | Description |
|---|---|
| `enrichMethylation()` | Main entry point. Accepts a `commaData` object (after `diffMethyl()` and `annotateSites()`) or a `results()` data.frame, and returns GO and KEGG `enrichResult`/`gseaResult` objects. |
| `gene_role` | Selects the biological perspective: `"target"` (genes methylated in/near a feature), `"regulator"` (sigma factors, TFs, RNA regulators with methylated binding sites), or `"both"`. Each role uses a different background universe. |
| `feature_type` | Annotation feature type to analyze (e.g. `"gene"`, `"promoter"`, `"protein_binding_site"`). Multiple types are run separately and returned as a named list. |
| `overlap_only` | When `TRUE`, only sites where `rel_position == 0` (inside the feature) contribute. `NULL` auto-detects: `TRUE` for large region features (gene, CDS, operon), `FALSE` for small regulatory features. |
| `score_metric` | GSEA ranking metric: `"combined"` (default, `-log10(padj) * sign(delta_beta)`), `"padj"`, or `"delta_beta"`. |
| `gene_score_agg` | Aggregation across multiple sites per gene: `"max"` (default, largest absolute score preserving sign) or `"mean"`. |
| `buildKEGGTermGene()` | Fetches all KEGG pathway-gene associations in two bulk API calls, returns a `term2gene`/`term2name` pair, optionally caches to RDS and translates KEGG IDs to gene symbols via `id_map`. |
| `buildKEGGGeneIDMap()` | Builds a `symbol` to `kegg_id` mapping from a single `KEGGREST::keggConv` call joined against an `OrgDb` or a manual `entrez2symbol` table. |
| `.extractGeneRoles()` | Internal helper that filters sites to a feature type, parses feature names into target and regulator genes using feature-type-aware rules, and returns a data.frame with `gene_id`, `role`, `role_type`, `site_key`, `dm_padj`, `dm_delta_beta`. |
| `.runEnrichmentForGeneMap()` | Internal helper that runs ORA and/or GSEA for one prepared site-gene data.frame, dispatching to `enrichGO`/`enricher` for GO and `enrichKEGG`/`enricher` for KEGG depending on which mapping inputs are supplied. |

## How it works

### Prerequisites

Before calling `enrichMethylation()`, the object must have differential methylation results (`dm_padj`, `dm_delta_beta` from `diffMethyl()`) and site annotations (from `annotateSites()`). For regulatory feature types, pass `metadata_cols = c("feature_subtype", "transcription_unit")` to `annotateSites()` so sigma factor identity and target gene information are captured. See [differential-methylation.md](systems--differential-methylation) for the DM backends and [comma-data.md](systems--comma-data) for the results structure.

### Site-to-gene mapping

The pipeline first calls `results(object)` to obtain a per-site data.frame. For each requested `feature_type`, `.extractGeneRoles()` filters sites to those annotated with that type, applies the `overlap_only` filter, then parses the feature names into target and regulator genes using feature-type-aware rules:

- `gene`, `CDS`, `tRNA`, `rRNA`, `ncRNA`: feature name is the gene symbol directly.
- `promoter`, `minus_10_signal`, `minus_35_signal`, `transcription_factor_binding_site`: strip trailing `p` or `pN` suffix, split on `-` for operonic promoters. Regulator is the sigma factor gene parsed from `feature_subtype_values` via the internal `.SIGMA_FACTOR_GENE_MAP` (e.g. `Sigma70` -> `rpoD`).
- `protein_binding_site`: target gene from `transcription_unit_values` (preferred) or from an "... of {promoter}" pattern. Regulator from the binding-protein name.
- `RNA_binding_site`: target from `transcription_unit_values` or a "regulating {gene}" pattern. Regulator from the first word if it matches a bacterial gene-name pattern.
- `terminator`: strip " terminator" suffix.

The result is a data.frame with columns `gene_id`, `role` (`"target"` or `"regulator"`), `role_type` (e.g. `"sigma_factor"`, `"TF_protein"`, `"RNA_regulator"`), `site_key`, `dm_padj`, `dm_delta_beta`.

### ORA

For over-representation analysis, significant genes are selected by `dm_padj <= padj_threshold` and `abs(dm_delta_beta) >= delta_beta_threshold`. The background universe depends on `gene_role`: for `"target"` it is all target genes with site coverage; for `"regulator"` it is all regulator genes of the same type found in the annotation for this feature type. GO ORA uses `enrichGO` (when `OrgDb` is supplied) or `enricher` (when a custom `TERM2GENE` is supplied). KEGG ORA uses `enrichKEGG` (when `organism` is supplied) or `enricher` with a pre-built `kegg_term2gene`.

### GSEA

For gene set enrichment analysis, `.computeGeneScores()` computes a per-gene score from the site-level statistics using `score_metric`, aggregates across sites per gene with `gene_score_agg`, and sorts decreasing. GO GSEA uses `gseGO` or `GSEA`; KEGG GSEA uses `gseKEGG` or `GSEA` with the pre-built mapping.

### KEGG offline path

`buildKEGGTermGene()` fetches all pathway-gene links via `KEGGREST::keggLink` and all pathway names via `KEGGREST::keggList` in two bulk requests, then returns a `list(term2gene, term2name)`. It can cache the result to an RDS file (with a 90-day staleness warning) and, when given an `id_map` from `buildKEGGGeneIDMap()`, translates KEGG-internal gene IDs (e.g. b-numbers for E. coli) to gene symbols matching the annotation. `buildKEGGGeneIDMap()` uses a single `KEGGREST::keggConv` call joined against either a Bioconductor `OrgDb` or a manual `entrez2symbol` data.frame, and can also cache to RDS. Pass the resulting `kegg_term2gene`/`kegg_term2name` to `enrichMethylation()` so results land in the `$kegg` slot with no live KEGG API calls during analysis.

### Return shape

When a single `feature_type` and `gene_role != "both"` are requested, the result is `list(go = ..., kegg = ...)`. When both `method = c("ora", "gsea")` are requested, each element is a nested `list(ora = ..., gsea = ...)`. Multiple `feature_type` values produce a named list per feature type. `gene_role = "both"` wraps each feature type's result in `list(target = ..., regulator = ...)`.

## Integration points

- Consumes `results()` output, which requires `diffMethyl()` to have run. See [differential-methylation.md](systems--differential-methylation).
- Depends on `annotateSites()` list-columns (`feature_names`, `feature_types`, `rel_position`, `feature_subtype_values`, `transcription_unit_values`). See [comma-data.md](systems--comma-data).
- Delegates all statistical enrichment to `clusterProfiler`, which is a required Suggests dependency.
- `buildKEGGTermGene()` and `buildKEGGGeneIDMap()` depend on `KEGGREST` (Suggests) and, for the `OrgDb` path, `AnnotationDbi`.
- Fits into the end-to-end workflow described in [analysis-workflow.md](features--analysis-workflow) as the interpretation step after DM testing and annotation.
- Sits within the overall system architecture documented in [architecture.md](overview--architecture).

## Entry points for modification

- To add a new feature-type parsing rule, extend `.parseTargetGenes()` and `.parseRegulatorGenes()` in `R/enrichment.R`, and update the `role_type` switch inside `.extractGeneRoles()`.
- To add a new GSEA score metric, extend the `switch()` in `.computeGeneScores()` and the `match.arg()` validation in `enrichMethylation()`.
- To support a new enrichment database beyond GO and KEGG, add a new mapping argument and dispatch branch in `.runEnrichmentForGeneMap()`.
- To change the sigma factor to gene symbol mapping, edit `.SIGMA_FACTOR_GENE_MAP` (users can also override via a custom `TERM2GENE`).
- To change which feature types default to `overlap_only = TRUE`, edit `.COMMA_REGION_FEATURE_TYPES`.

## Key source files

| File | Role |
|---|---|
| `R/enrichment.R` | All exported enrichment functions and internal helpers (site-to-gene mapping, role extraction, ORA/GSEA dispatch, KEGG offline builders). |

## Contributors

- Carl
