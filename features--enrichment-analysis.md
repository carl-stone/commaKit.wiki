# Enrichment analysis

Active contributors: Carl Stone

## Purpose

Enrichment analysis maps per-site differential methylation statistics up to the gene level and tests whether genes that carry differential methylation are over-represented in, or coordinately shifted across, biological gene sets. commaKit supports Gene Ontology (GO) and KEGG pathway ontologies, and runs either over-representation analysis (ORA) or gene set enrichment analysis (GSEA) through [clusterProfiler](https://bioconductor.org/packages/clusterProfiler/). It works for model organisms via standard Bioconductor databases and for any organism via a custom `TERM2GENE` mapping.

Enrichment consumes annotated results, so sites must be annotated with [Site annotation](features--site-annotation) (`annotateSites()`) after [Differential methylation](features--differential-methylation) (`diffMethyl()`) has produced `dm_padj` and `dm_delta_beta`.

## Key functions

| Function | File | Description |
|---|---|---|
| `enrichMethylation()` | `R/enrichment.R` | Maps site-level differential methylation to genes by feature type and gene role, then runs GO and/or KEGG ORA and/or GSEA. |
| `buildKEGGTermGene()` | `R/enrichment.R` | Fetches all KEGG pathway-gene associations for an organism in two bulk API calls and returns `term2gene` and `term2name`, optionally cached to RDS. |
| `buildKEGGGeneIDMap()` | `R/enrichment.R` | Fetches the NCBI Gene ID to KEGG gene ID correspondence in one bulk API call and joins it to gene symbols, so KEGG IDs (e.g. b-numbers) can be translated to symbols used in annotation. |

## How it works

### Site-to-gene mapping and gene roles

`enrichMethylation()` reads a results data frame (or a `commaData` object) and explodes the list-valued annotation column (default `feature_names`) so that each site-gene pair becomes a row. The `gene_role` argument selects which biological question is asked, and the comparison universe changes with it:

- `target` (default): which target genes have methylated sites in or near a feature type? Sites overlapping gene bodies map to those genes; the background universe is all genes that carry sites.
- `regulator`: which regulators (sigma factors, transcription factors, RNA regulators) have methylated binding sites? Gene products that bind near differentially methylated sites are mapped; the background universe is restricted to regulators of the same type found in the annotation for that feature type.
- `both`: target and regulator enrichments are run separately and returned as a named list `list(target = ..., regulator = ...)`.

Gene names are parsed with feature-type-aware rules (`.parseTargetGenes()` and `.parseRegulatorGenes()`). For example, promoter and binding-site names have a trailing `p`/`pN` suffix stripped and are split on `-` for operons; `protein_binding_site` and `RNA_binding_site` features prefer the `transcription_unit` attribute when it was captured via `annotateSites(metadata_cols = ...)`, and sigma-factor names are translated to E. coli gene symbols via `.SIGMA_FACTOR_GENE_MAP`. The `overlap_only` argument restricts to sites where `rel_position == 0`; when left `NULL` it auto-detects, defaulting to `TRUE` for large region feature types (gene, CDS, operon, etc.) and `FALSE` for small regulatory features.

### ORA and GSEA

`.runEnrichmentForGeneMap()` runs the requested methods for each feature-type and gene-role subset:

- ORA selects significant genes by `padj_threshold` (default 0.05) and `delta_beta_threshold` (default 0.1), then calls `clusterProfiler::enrichGO()` / `enrichKEGG()` or `enricher()` with the supplied universe.
- GSEA computes a per-gene score with `.computeGeneScores()` and calls `gseGO()` / `gseKEGG()` or `GSEA()`. The `score_metric` is `combined` (`-log10(padj) * sign(delta_beta)`, default), `padj`, or `delta_beta`; when several sites map to one gene the score is aggregated with `gene_score_agg` (`max`, default, keeps the largest absolute score and its sign, or `mean`).

GO results land in the `$go` slot, KEGG results in the `$kegg` slot.

### Offline KEGG path

`clusterProfiler::enrichKEGG()` and `gseKEGG()` fire one HTTP request per pathway, which quickly exceeds the KEGG API rate limit for organisms with many pathways. `buildKEGGTermGene()` avoids this fragile per-pathway online path by retrieving the same data in two bulk calls (`KEGGREST::keggLink()` for gene-pathway links and `KEGGREST::keggList()` for pathway names) and caching the result to an RDS file. Once cached, subsequent calls load from disk with no network access; a warning is issued when a cache file is older than 90 days. `buildKEGGGeneIDMap()` similarly uses a single `KEGGREST::keggConv()` call to build the symbol translation table. The resulting `term2gene`/`term2name` are passed to `enrichMethylation()` as `kegg_term2gene`/`kegg_term2name`, which take precedence over the live `organism` argument.

```mermaid
flowchart TD
  A[commaData or results data.frame] --> B{annotated by annotateSites?}
  B -->|yes| C[explode feature_names to site-gene pairs]
  C --> D{gene_role}
  D -->|target| E[target genes; universe = all genes with sites]
  D -->|regulator| F[regulator genes; universe = regulators of this type]
  D -->|both| G[run target and regulator separately]
  E --> H{method}
  F --> H
  G --> H
  H -->|ora| I[enrichGO / enrichKEGG / enricher]
  H -->|gsea| J[gseGO / gseKEGG / GSEA on ranked gene scores]
  I --> K[result: list go, kegg]
  J --> K
  subgraph KEGG mapping
    L[buildKEGGGeneIDMap: 1 keggConv call] --> M[buildKEGGTermGene: 2 bulk calls cached to RDS]
  end
  M -->|kegg_term2gene, kegg_term2name| H
```

## Integration points

- Requires `dm_padj` and `dm_delta_beta` from `diffMethyl()`; see [Differential methylation](features--differential-methylation).
- Requires per-site feature associations from `annotateSites()`; see [Site annotation](features--site-annotation). For regulatory roles, annotate with `metadata_cols = c("feature_subtype", "transcription_unit")`.
- Suggested packages are loaded only when needed and are guarded with `requireNamespace()`: `clusterProfiler`, `KEGGREST`, `AnnotationDbi`, and an `OrgDb` such as `org.EcK12.eg.db`. Missing packages produce an instructive `BiocManager::install()` message rather than an error at load time.
- The `gene_role` model, the offline KEGG approach, and genome-size sourcing are recorded in [Design decisions](background--design-decisions) (D-005 gene_role, D-006 KEGG offline, D-009 seqinfo genome size).

## Entry points for modification

- Add or change feature-type parsing rules in `.parseTargetGenes()` and `.parseRegulatorGenes()` in `R/enrichment.R`.
- Adjust auto-detection of `overlap_only` via the `.COMMA_REGION_FEATURE_TYPES` constant.
- Extend organism support for regulator parsing through `.SIGMA_FACTOR_GENE_MAP` or by supplying a custom `TERM2GENE`.
- Change GSEA scoring or aggregation in `.computeGeneScores()`.
- Modify the ORA/GSEA dispatch and clusterProfiler calls in `.runEnrichmentForGeneMap()`.

## Key source files

| File | Role |
|---|---|
| `R/enrichment.R` | All exported enrichment functions plus the internal site-to-gene mapping, role parsing, scoring, and ORA/GSEA dispatch helpers. |
