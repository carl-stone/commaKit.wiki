# Getting started

This page covers installing commaKit, running a first analysis on the bundled example data, and pointers to the full vignettes.

## Prerequisites

- R >= 4.3.0. CI is pinned to R 4.5 because the S4Vectors C API breaks in R 4.6.0 (see [Debugging](how-to-contribute--debugging)).
- Core dependencies come from Bioconductor: `GenomicRanges`, `GenomeInfoDb`, `IRanges`, `S4Vectors`, `SummarizedExperiment`, plus `BiocGenerics`. CRAN dependencies include `ggplot2` and `zoo`. See [Dependencies](reference--dependencies).
- Optional backends and features live in `Suggests`: `methylKit`, `limma`, `clusterProfiler`, `KEGGREST`, `Rsamtools`, `BSgenome`, `Biostrings`, `rtracklayer`, and others. Install these only if you use the corresponding path.

## Install

```r
# Development version from GitHub. commaKit is not yet on Bioconductor.
if (!requireNamespace("devtools", quietly = TRUE)) {
  install.packages("devtools")
}
devtools::install_github("carl-stone/commaKit")
```

## Example data

commaKit ships a small synthetic dataset for examples and tests: 588 methylation sites across six samples on a 100 kb toy chromosome (393 6mA/GATC sites and 195 5mC/CCWGG sites). It is generated deterministically by `data-raw/create_example_data.R` (seed `1312`).

```r
library(commaKit)
data(comma_example_data)
comma_example_data
#> class: commaData
#> sites: 588 | samples: 6
#> mod types: 5mC, 6mA
#> motifs: CCWGG, GATC
#> mod contexts: 5mC_CCWGG, 6mA_GATC
#> conditions: control, treatment
#> genome: 1 chromosome (100,000 bp total)
```

## A first analysis

```r
library(commaKit)
data(comma_example_data)

# 1. Quality control
ms <- methylomeSummary(comma_example_data)
plot_coverage(comma_example_data)
plot_methylation_distribution(comma_example_data)
plot_pca(comma_example_data, color_by = "condition")

# 2. Annotate sites to genomic features
annotated <- annotateSites(comma_example_data, keep = "overlap")

# 3. Test differential methylation (one two-level design variable for v1)
cd_dm <- diffMethyl(comma_example_data, formula = ~condition, mod_type = "6mA")
res <- results(cd_dm)
sig <- filterResults(cd_dm, padj = 0.05, delta_beta = 0.2)
plot_volcano(res)
plot_heatmap(res, cd_dm, n_sites = 30L)

# 4. Export a browser track
writeBED(cd_dm, file = "results_6mA.bed", sample = "ctrl_1", mod_type = "6mA")
```

## Importing your own data

The most common path is modkit pileup bedMethyl. The constructor is strict about input; see [Data import](features--data-import) and the import-troubleshooting vignette for failure modes.

```r
files <- c(
  ctrl_1  = "path/to/ctrl_rep1.bed",
  treat_1 = "path/to/treat_rep1.bed"
  # ... one file per sample
)
col_data <- data.frame(
  sample_name = names(files),
  condition = c("control", "treatment"),
  replicate = c(1L, 1L)
)
obj <- commaData(
  files = files,
  colData = col_data,
  genome = "path/to/genome.fa",
  annotation = "path/to/genes.gff3",
  motif = "GATC",
  min_coverage = 5L,
  caller = "modkit"
)
```

## Build, test, and check

From the repository root:

```bash
Rscript -e "devtools::test()"                                  # run the test suite
Rscript -e "testthat::test_file('tests/testthat/test-diffMethyl.R')"  # a single file
Rscript -e "devtools::document()"                              # regenerate man/ and NAMESPACE
Rscript -e "styler::style_pkg()"                               # format to tidyverse style
Rscript -e "devtools::check()"                                 # full R CMD check
```

See [Development workflow](how-to-contribute--development-workflow) and [Testing](how-to-contribute--testing) for details.

## Documentation and vignettes

```r
?commaKit
?commaData
?diffMethyl
```

Vignettes:

- `vignette("getting-started", package = "commaKit")` — end-to-end analysis from example data.
- `vignette("understanding-commaData", package = "commaKit")` — object model, assays, provenance, result layers.
- `vignette("import-troubleshooting", package = "commaKit")` — modkit, Dorado, Megalodon, genome, annotation input issues.
- `vignette("multiple-modification-types", package = "commaKit")` — joint analysis of multiple modification contexts.
