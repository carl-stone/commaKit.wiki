# Getting started

## Prerequisites

- R >= 4.3.0 (CI pinned to R 4.5)
- Bioconductor 3.22 (RELEASE_3_22)
- A C compiler (for Bioconductor dependencies from source)

## Installation

```r
# Development version from GitHub
devtools::install_github("carl-stone/commaKit")

# Not yet on Bioconductor; install from GitHub for now.
```

### Optional dependencies

Some features require suggested packages that are not installed automatically:

| Package | Required for |
|---------|-------------|
| methylKit | `diffMethyl(method = "methylkit")` (default backend) |
| limma | `diffMethyl(method = "limma")` and `diffMethyl(method = "quasi_f")` |
| clusterProfiler | `enrichMethylation()` |
| org.EcK12.eg.db | KEGG enrichment with E. coli |
| KEGGREST | `buildKEGGTermGene()` and `buildKEGGGeneIDMap()` |
| BSgenome | `findMotifSites()` with BSgenome objects |
| Biostrings | Genome as `DNAStringSet` |
| rtracklayer | `loadAnnotation()` with GFF3/BED |
| patchwork | Multi-panel plot composition |

```r
BiocManager::install(c("methylKit", "limma", "clusterProfiler", "KEGGREST"))
```

## Quick start with example data

commaKit includes a synthetic dataset for testing and demonstrations:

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

### QC

```r
ms <- methylomeSummary(comma_example_data)
plot_coverage(comma_example_data)
plot_methylation_distribution(comma_example_data)
plot_pca(comma_example_data, color_by = "condition")
```

### Annotate

```r
annotated <- annotateSites(comma_example_data, keep = "overlap")
plot_metagene(comma_example_data, feature = "gene")
```

### Differential methylation

```r
cd_dm <- diffMethyl(comma_example_data, formula = ~ condition, mod_type = "6mA")
res <- results(cd_dm)
sig <- filterResults(cd_dm, padj = 0.05, delta_beta = 0.2)
plot_volcano(res)
plot_heatmap(res, cd_dm, n_sites = 30L)
```

### Enrichment

```r
cd_dm <- annotateSites(cd_dm, keep = "overlap")
enr <- enrichMethylation(cd_dm, ont = "BP", gene_role = "target")
```

### Export

```r
writeBED(cd_dm, file = "results_6mA.bed", sample = "ctrl_1", mod_type = "6mA")
```

## Building from source

```bash
git clone https://github.com/carl-stone/commaKit.git
cd commaKit
Rscript -e "devtools::install()"
```

## Running tests

```bash
# Full test suite
Rscript -e "devtools::test()"

# Filtered tests
Rscript -e "devtools::test(filter = 'diffMethyl')"

# Single test file
Rscript -e "testthat::test_file('tests/testthat/test-diffMethyl.R')"
```

## Package check

```bash
# Fast check (skip vignettes)
Rscript -e "devtools::check(build_args = c('--no-build-vignettes'))"

# Full check
Rscript -e "devtools::check()"
```

## Documentation

```bash
# Regenerate Rd files from roxygen
Rscript -e "devtools::document()"
```

Four vignettes are included:

- **Getting Started** -- `vignette("getting-started", package = "commaKit")`
- **Understanding commaData** -- `vignette("understanding-commaData", package = "commaKit")`
- **Import Troubleshooting** -- `vignette("import-troubleshooting", package = "commaKit")`
- **Multiple Modification Types** -- `vignette("multiple-modification-types", package = "commaKit")`

## See also

- [Analysis workflow](features--analysis-workflow) -- end-to-end walkthrough
- [Testing](how-to-contribute--testing) -- test framework details
- [Tooling](how-to-contribute--tooling) -- CI and build system
