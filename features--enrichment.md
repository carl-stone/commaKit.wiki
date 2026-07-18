# Enrichment

Active contributors: carl-stone

## Purpose

`enrichMethylation()` lifts per-site differential methylation results up to the
gene level and runs gene set enrichment with `clusterProfiler`, supporting both
over-representation analysis (ORA) and gene set enrichment analysis (GSEA)
against GO terms and KEGG pathways. It answers questions like "which pathways are
enriched among genes that gain or lose methylation between conditions?" The
function is designed for bacterial genomes, where a methylated site can matter
either because it sits in a target gene body or because it sits in a regulator's
binding site, and it offers an offline KEGG mapping path so analyses do not
depend on live per-pathway HTTP calls.

## Directory layout

Enrichment lives in a single source file:

- `R/enrichment.R` - the exported `enrichMethylation()`, `buildKEGGGeneIDMap()`,
  and `buildKEGGTermGene()`, plus internal helpers for gene-role extraction,
  scoring, and clusterProfiler dispatch.

It consumes results from `R/diffMethyl.R` (via `R/results_methods.R`) and
annotations from `annotateSites()`.

## Key abstractions

| Abstraction | Where | What it is |
|---|---|---|
| `enrichMethylation()` | `R/enrichment.R` | Main entry point; maps sites to genes, builds universes, runs ORA/GSEA. |
| `buildKEGGGeneIDMap()` | `R/enrichment.R` | One KEGG API call to map gene symbols to KEGG gene IDs; cacheable RDS. |
| `buildKEGGTermGene()` | `R/enrichment.R` | Two KEGG API calls to build pathway-gene and pathway-name tables; cacheable RDS. |
| `.extractGeneRoles()` | `R/enrichment.R` | Parses target versus regulator genes per feature type. |
| `.computeGeneScores()` | `R/enrichment.R` | Aggregates per-site stats into a per-gene GSEA ranking score. |
| `.runEnrichmentForGeneMap()` | `R/enrichment.R` | Dispatches GO and KEGG ORA/GSEA through clusterProfiler. |

## How it works

`enrichMethylation()` extracts a results `data.frame`, loops over the requested
feature types, builds a site-to-gene role table, chooses the appropriate gene
universe per role, and runs the requested analyses through clusterProfiler.

```mermaid
flowchart TD
    A[commaData or results data.frame] --> B[Extract results: dm_padj, dm_delta_beta, feature cols]
    B --> C{For each feature_type}
    C --> D[.extractGeneRoles: target vs regulator genes]
    D --> E{gene_role}
    E -->|target| F[Universe = all genes with coverage]
    E -->|regulator| G[Universe = all regulators of this type]
    E -->|both| H[Run target and regulator separately]
    F --> I[.runEnrichmentForGeneMap]
    G --> I
    H --> I
    I --> J{method}
    J -->|ora| K[clusterProfiler ORA on significant genes]
    J -->|gsea| L[clusterProfiler GSEA on ranked genes]
    K --> M[list of go and kegg enrichResult]
    L --> M
```

### GO and KEGG, ORA and GSEA

`method` selects one or both of `"ora"` and `"gsea"`. For each requested feature
type and gene role, the function returns a named list `list(go = ..., kegg = ...)`,
each element being a clusterProfiler `enrichResult` (ORA) or `gseaResult` (GSEA),
or `NULL`. When both methods run, each slot becomes `list(ora = ..., gsea = ...)`.

- GO enrichment uses either an `OrgDb` Bioconductor object (with `keyType` and
  `ont` = `"BP"`, `"MF"`, `"CC"`, or `"ALL"`) or a custom `TERM2GENE`
  data.frame; results land in the `$go` slot.
- KEGG enrichment uses either a pre-built `kegg_term2gene` mapping (preferred,
  offline) or a live `organism` code; results land in the `$kegg` slot.

ORA selects significant genes using `padj_threshold` and
`delta_beta_threshold`. GSEA ranks genes by a per-gene score set by
`score_metric`: `"combined"` (`-log10(padj) * sign(delta_beta)`, the default,
capturing significance and direction), `"padj"` (significance only), or
`"delta_beta"` (effect size). When multiple sites map to one gene, scores are
aggregated with `gene_score_agg` (`"max"`, the default, keeps the largest
absolute score with its sign, or `"mean"`).

### gene_role semantics (target, regulator, both)

Different feature types ask different biological questions, and the comparison
universe changes with the question. `gene_role` selects the perspective (D-005):

- `target` (default): which target genes have methylated sites in or near this
  feature type? The universe is all genes with site coverage (all target genes).
- `regulator`: which regulators (sigma factors, transcription factors, RNA
  regulators) have methylated binding sites? The universe is all regulators of
  the same type found in the annotation for that feature type.
- `both`: run target and regulator enrichment separately and return
  `list(target = ..., regulator = ...)` per feature type.

`.extractGeneRoles()` applies feature-type-aware parsing rules to turn feature
names into gene identifiers (for example stripping promoter `p`/`pN` suffixes,
splitting operonic promoters on `-`, or reading target genes from a
`transcription_unit` attribute for binding-site features). `overlap_only`
controls whether only sites inside a feature (`rel_position == 0`) contribute; it
auto-detects `TRUE` for large region features and `FALSE` for small regulatory
features when left `NULL`.

### The offline KEGG mapping path

Running KEGG enrichment against a live `organism` code fires one HTTP request per
pathway, which can exceed the KEGG API rate limit. commaKit's recommended path
builds the mappings once, caches them as RDS, and then runs enrichment with no
network access (D-006):

1. `buildKEGGGeneIDMap(organism, OrgDb = ...)` (or `entrez2symbol = ...`) makes a
   single `KEGGREST::keggConv()` call to map NCBI Gene IDs to KEGG gene IDs,
   joins against gene symbols, and returns a `data.frame(symbol, kegg_id)`. This
   translation is needed because `buildKEGGTermGene()` returns KEGG-internal IDs
   (b-numbers for E. coli, Entrez IDs for human), while annotation data uses gene
   symbols from the GFF3 `Name=` attribute; without translation nothing matches.
2. `buildKEGGTermGene(organism, id_map = <the map above>)` makes two bulk calls,
   `KEGGREST::keggLink("pathway", organism)` and
   `KEGGREST::keggList("pathway", organism)`, and returns
   `list(term2gene, term2name)`, optionally translating KEGG IDs to symbols via
   `id_map`.
3. Pass the resulting `kegg_term2gene` (and `kegg_term2name`) to
   `enrichMethylation()`. It takes precedence over `organism` and makes no live
   KEGG calls.

Both builder functions accept a `file` argument: if the RDS exists it is loaded
and returned with no API calls; otherwise the result is built and saved. A cache
older than 90 days triggers a refresh warning. This keeps the total live KEGG
footprint at one call for `buildKEGGGeneIDMap()` and two for
`buildKEGGTermGene()`, regardless of how many analyses reuse the cache.

### clusterProfiler usage

`enrichMethylation()` requires the `clusterProfiler` package and dispatches to it
through `.runEnrichmentForGeneMap()`. GO analysis maps to `clusterProfiler` GO
functions or a `TERM2GENE`/`TERM2NAME`-driven enricher; KEGG analysis uses the
supplied `kegg_term2gene`/`kegg_term2name` mapping as a custom term set.
clusterProfiler cutoffs are exposed as `pvalueCutoff`, `qvalueCutoff` (ORA),
`minGSSize`, and `maxGSSize`.

### Prerequisites and the synthetic-data caveat

Before calling `enrichMethylation()` you must:

1. Run `diffMethyl()` so each site has `dm_padj` and `dm_delta_beta`.
2. Run `annotateSites()` so each site has feature identifiers (`feature_names`,
   `feature_types`, and optionally `transcription_unit`/`feature_subtype` for
   regulatory roles). See [Annotation](features--annotation).

The bundled `comma_example_data` uses synthetic gene identifiers (`geneA`,
`geneB`, `geneC`, and similar, generated in `data-raw/create_example_data.R`).
These do not correspond to any real organism, so real GO/KEGG enrichment against
them returns nothing meaningful. Examples in the package therefore use a small
custom `TERM2GENE` table to demonstrate the mechanics without network access.
Real enrichment needs real annotations: a GFF3 whose gene symbols match an
`OrgDb`/KEGG organism, plus the corresponding mappings.

```r
data(comma_example_data)
dm  <- diffMethyl(comma_example_data, formula = ~condition, mod_type = "6mA")
ann <- annotateSites(dm, annotation(comma_example_data), keep = "overlap")

fake_t2g <- data.frame(
  term = c("PATH:01", "PATH:01", "PATH:02"),
  gene = c("geneA", "geneB", "geneC")
)
res <- enrichMethylation(ann, TERM2GENE = fake_t2g, method = c("ora", "gsea"))
```

## Integration points

- Consumes `dm_padj` and `dm_delta_beta` from the active `diffMethyl()` result
  layer via `results()`, and feature columns from `annotateSites()`.
- Depends on `clusterProfiler` (required at analysis time), `KEGGREST` (only for
  the KEGG builder functions), and optionally an `OrgDb` for GO analysis.
- Accepts either a `commaData` object or a plain `results()` data.frame as input.

## Entry points for modification

- Add or change gene-role parsing per feature type: `.extractGeneRoles()` and
  the target/regulator parsers in `R/enrichment.R`.
- Change GSEA scoring: `.computeGeneScores()` in `R/enrichment.R`.
- Change clusterProfiler dispatch or cutoffs: `.runEnrichmentForGeneMap()` and
  the call-spec helpers in `R/enrichment.R`.
- Change the offline KEGG path or caching: `buildKEGGGeneIDMap()` and
  `buildKEGGTermGene()` in `R/enrichment.R`.

## Key source files

| File | Role |
|---|---|
| `R/enrichment.R` | `enrichMethylation()`, KEGG builders, gene-role and scoring helpers, clusterProfiler dispatch. |
| `R/results_methods.R` | `results()` used to extract the DM statistics enrichment consumes. |
| `data-raw/create_example_data.R` | Generates the synthetic example annotation (`geneA`..`geneE`). |

## Related pages

- [Differential methylation](differential-methylation/index.md)
- [Statistical backends](differential-methylation/backends.md)
- [Annotation](features--annotation)
- [The commaData object](primitives--commadata)
- [Design decisions](background--design-decisions)
