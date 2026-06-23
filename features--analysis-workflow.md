# Analysis workflow

The commaKit analysis pipeline flows from raw methylation caller files through quality control, annotation, differential methylation, enrichment, visualization, and export. Every step accepts and returns the `commaData` container, so the pipeline is a chain of transformations on a single object.

## Step 1: Data import

Construct a `commaData` object from per-sample methylation files. The constructor parses caller output, merges samples by `GRanges` overlap with `mod_type`/`motif` checks, and stores everything in a `RangedSummarizedExperiment` extension.

```r
library(commaKit)

files <- c(
  ctrl_1  = "path/to/ctrl_rep1.bed",
  ctrl_2  = "path/to/ctrl_rep2.bed",
  ctrl_3  = "path/to/ctrl_rep3.bed",
  treat_1 = "path/to/treat_rep1.bed",
  treat_2 = "path/to/treat_rep2.bed",
  treat_3 = "path/to/treat_rep3.bed"
)

col_data <- data.frame(
  sample_name = c("ctrl_1", "ctrl_2", "ctrl_3", "treat_1", "treat_2", "treat_3"),
  condition   = c("control", "control", "control", "treatment", "treatment", "treatment"),
  replicate   = c(1L, 2L, 3L, 1L, 2L, 3L)
)

obj <- commaData(
  files        = files,
  colData      = col_data,
  genome       = "path/to/genome.fa",
  annotation   = "path/to/genes.gff3",
  motif        = "GATC",
  min_coverage = 5L,
  caller       = "modkit"
)
```

Three callers are supported: modkit (primary, BED), Dorado (BAM with MM/ML tags), and Megalodon (legacy, BED). See [Parsers](systems--parsers) for details.

A built-in synthetic dataset is available for testing:

```r
data(comma_example_data)
# 588 sites, 6 samples, 100 kb genome, 6mA_GATC and 5mC_CCWGG
```

## Step 2: Quality control

`methylomeSummary()` returns per-sample distribution statistics:

```r
ms <- methylomeSummary(comma_example_data)
ms[, c("sample_name", "condition", "mean_beta", "median_beta",
       "frac_methylated", "n_covered")]
```

`plot_coverage()` shows sequencing depth distribution per sample. `plot_methylation_distribution()` plots beta value density, faceted by modification type. Bacterial methylomes often show bimodal distributions. `plot_pca()` runs PCA on variance-stabilized M-values for sample-level QC, with `return_data = TRUE` for custom plotting.

```r
plot_coverage(comma_example_data)
plot_methylation_distribution(comma_example_data)
plot_pca(comma_example_data, color_by = "condition")
```

Additional QC functions: `coverageDepth()` for per-sample depth summaries, `varianceByDepth()` for variance versus depth diagnostics, and `mValues()` for beta-to-M-value conversion.

## Step 3: Annotate sites

`annotateSites()` maps methylation sites to genomic features using `GenomicRanges::findOverlaps()`. Three modes are available:

| Mode | Description |
|---|---|
| `"overlap"` | Sites overlapping feature boundaries |
| `"proximity"` | Nearest feature with signed distance |
| `"metagene"` | Normalized position 0-1 within feature bodies |

All associations are stored as list-columns (`feature_types`, `feature_names`, `rel_position`, `frac_position`). Intergenic sites have length-0 entries.

```r
annotated <- annotateSites(comma_example_data, keep = "overlap")
```

`plot_metagene()` shows the average methylation profile across gene bodies:

```r
plot_metagene(comma_example_data, feature = "gene")
```

## Step 4: Genome track visualization

`plot_genome_track()` produces a genome browser-style scatter plot of methylation along a chromosomal region:

```r
plot_genome_track(comma_example_data, chromosome = "chr_sim",
                  start = 1L, end = 10000L, mod_type = "6mA")
```

## Step 5: Differential methylation

`diffMethyl()` tests each site for differential methylation between conditions. The formula must name one two-level comparison variable (e.g., `~ condition`). Multi-factor formulas are not yet supported. The result is stored as a named result layer mirrored to `rowData` as `dm_*` columns.

Three statistical backends are available:

| Backend | Method | Key feature |
|---|---|---|
| `methylkit` (default) | methylKit logistic regression | Compatibility with established workflows |
| `limma` | limma on M-values | Fast, empirical Bayes shrinkage |
| `quasi_f` | Quasi-binomial F-test | Count-aware, genome-wide correction inside commaKit |

```r
cd_dm <- diffMethyl(comma_example_data, formula = ~ condition,
                    mod_type = "6mA")
```

Extract and filter results with a DESeq2-style interface:

```r
resultLayers(cd_dm)
res <- results(cd_dm)
sig <- filterResults(cd_dm, padj = 0.05, delta_beta = 0.2)
```

Effect sizes are reported on the beta scale (0-1). Multiple testing correction is genome-wide across all `mod_context` values tested in that call. See [Differential methylation](systems--differential-methylation) for details.

## Step 6: DM visualization

`plot_volcano()` displays effect size versus significance:

```r
plot_volcano(res)
```

`plot_heatmap()` shows per-sample beta values for top differentially methylated sites:

```r
plot_heatmap(res, cd_dm, n_sites = 30L)
```

## Step 7: Enrichment analysis

`enrichMethylation()` performs gene set enrichment on differentially methylated genes. It supports GO and KEGG ontologies, ORA and GSEA methods, and distinguishes target genes (where DM sites overlap gene bodies) from regulator genes (whose products bind near DM sites).

```r
cd_dm <- annotateSites(cd_dm, keep = "overlap")
enr <- enrichMethylation(cd_dm, ont = "BP", gene_role = "target")
```

For KEGG enrichment, use the offline path with pre-built term-to-gene mappings to avoid API rate limits:

```r
kegg_t2g <- buildKEGGTermGene("eco", file = "kegg_eco.rds")
id_map <- buildKEGGGeneIDMap("eco", OrgDb = org.EcK12.eg.db::org.EcK12.eg.db)
enr_kegg <- enrichMethylation(cd_dm, kegg_term2gene = kegg_t2g$term2gene,
                              kegg_term2name = kegg_t2g$term2name)
```

## Step 8: TSS profiles

`plot_tss_profile()` shows methylation centered on transcription start sites, with optional regulatory element coloring:

```r
plot_tss_profile(comma_example_data, feature_type = "gene")
```

## Step 9: Export

`writeBED()` exports sites to BED format with 0-based coordinates:

```r
writeBED(cd_dm, file = "results_6mA.bed", sample = "ctrl_1", mod_type = "6mA")
```

## Multi-modification-type support

A single `commaData` object can hold 6mA, 5mC, and 4mC sites simultaneously. The `mod_type` argument is available on every analysis function:

```r
modTypes(comma_example_data)       # "5mC" "6mA"
modContexts(comma_example_data)    # "5mC_CCWGG" "6mA_GATC"
obj_6mA <- filterSites(comma_example_data, mod_type = "6mA")
```

For a complete joint 6mA + 5mC analysis, see the Multiple Modification Types vignette: `vignette("multiple-modification-types", package = "commaKit")`.

## Key source files

| File | Purpose |
|---|---|
| `R/commaData_constructor.R` | Constructor and sample merging |
| `R/methylome_summary.R` | Per-sample QC statistics |
| `R/annotateSites.R` | Site-to-feature annotation |
| `R/diffMethyl.R` | Differential methylation testing |
| `R/results_methods.R` | Results extraction and filtering |
| `R/enrichment.R` | GO/KEGG enrichment analysis |
| `R/writeBED.R` | BED export |
| `R/plot_*.R` | Eight visualization functions |

## See also

- [Getting started](overview--getting-started) -- installation and quick start
- [Systems](systems) -- internal subsystem documentation
- [Design decisions](background--design-decisions) -- rationale for analysis choices
