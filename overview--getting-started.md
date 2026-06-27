# Getting started

This page covers installing commaKit, setting up a development environment, and running your first analysis with the bundled example data.

## Prerequisites

- R `>= 4.3.0`. Continuous integration runs on R 4.5 inside the `bioconductor/bioconductor_docker:RELEASE_3_22` image. R 4.6.0 is currently avoided because the S4Vectors C API breaks there (see [pitfalls](background--pitfalls)).
- A Bioconductor installation. The required imports (`SummarizedExperiment`, `GenomicRanges`, `GenomeInfoDb`, `IRanges`, `S4Vectors`, `BiocGenerics`) are Bioconductor packages.

## Installing the package

```r
# Development version from GitHub
devtools::install_github("carl-stone/commaKit")
```

commaKit is not yet on Bioconductor; install from GitHub for now. See the [roadmap](lore) for the path toward a Bioconductor submission.

## First analysis with example data

A synthetic dataset ships with the package: 588 sites across 6 samples on a simulated 100 kb genome, with two modification contexts (`6mA_GATC` and `5mC_CCWGG`).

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

# Quality control
methylomeSummary(comma_example_data)
plot_pca(comma_example_data, color_by = "condition")

# Differential methylation for 6mA
cd_dm <- diffMethyl(comma_example_data, formula = ~ condition, mod_type = "6mA")
res <- results(cd_dm)
sig <- filterResults(cd_dm, padj = 0.05, delta_beta = 0.2)

# Visualize
plot_volcano(res)
plot_heatmap(res, cd_dm, n_sites = 30L)
```

Construct your own object from caller output with `commaData()`:

```r
files <- c(
  ctrl_1 = "path/to/ctrl_rep1.bed",
  treat_1 = "path/to/treat_rep1.bed"
)
col_data <- data.frame(
  sample_name = c("ctrl_1", "treat_1"),
  condition   = c("control", "treatment"),
  replicate   = c(1L, 1L)
)
obj <- commaData(
  files = files, colData = col_data,
  genome = "path/to/genome.fa", annotation = "path/to/genes.gff3",
  min_coverage = 5L, caller = "modkit"
)
```

See [Data import](features--data-import) for caller-specific details and [configuration](reference--configuration) for every constructor argument.

## Developer setup

Clone the repository and work through the R package toolchain.

```bash
git clone https://github.com/carl-stone/commaKit.git
cd commaKit
```

The repository pins R 4.5 and provides `renv.lock` for a reproducible dependency set. A `dev/run-r-4.5.sh` helper and a `.devcontainer/` configuration are available for matching the CI environment.

## Build, test, and check

The canonical validation commands (run with the narrowest one that proves your change):

```bash
# Run the full test suite
Rscript -e "devtools::test()"

# Run a single file's tests
Rscript -e "testthat::test_file('tests/testthat/test-annotateSites.R')"

# Filter tests by name
Rscript -e "devtools::test(filter = 'diffMethyl')"

# Regenerate Rd docs after roxygen edits
Rscript -e "devtools::document()"

# Format code (CI enforces the tidyverse style guide)
Rscript -e "styler::style_pkg()"

# Full package check (escalate for API, vignette, or dependency changes)
Rscript -e "devtools::check()"

# Per-file test timing report
Rscript dev/test-timing.R
```

For the full development loop (branching, PRs, review expectations), see [development workflow](how-to-contribute--development-workflow). For test conventions, see [testing](how-to-contribute--testing).

## Vignettes

Four long-form tutorials ship with the package:

```r
vignette("getting-started", package = "commaKit")
vignette("understanding-commaData", package = "commaKit")
vignette("import-troubleshooting", package = "commaKit")
vignette("multiple-modification-types", package = "commaKit")
```
