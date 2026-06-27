# Dependencies

commaKit depends on R >= 4.3.0 with Bioconductor 3.22 (RELEASE_3_22). CI is pinned to R 4.5. The package uses base R and Bioconductor APIs, with explicit narrow dependencies only. No tidyverse.

## R version requirements

| Requirement | Value |
|---|---|
| R minimum | >= 4.3.0 |
| CI target | R 4.5 (pinned because S4Vectors C API breaks in R 4.6.0) |
| renv.lock R version | 4.5.3 |
| Bioconductor version | 3.22 (RELEASE_3_22) |

## Imports (hard dependencies)

These packages are required and installed automatically with commaKit.

| Package | Purpose |
|---|---|
| `BiocGenerics` | Generic function infrastructure (`annotation`, `seqinfo`) |
| `GenomicRanges` | `GRanges` for genomic positions, `findOverlaps()` for alignment |
| `GenomeInfoDb` | `Seqinfo` for chromosome sizes and genome metadata |
| `IRanges` | Interval arithmetic support for `GRanges` |
| `S4Vectors` | `DataFrame`, `CharacterList`, `IntegerList`, `NumericList` for list-columns |
| `SummarizedExperiment` | Base class for `commaData` (`RangedSummarizedExperiment`) |
| `zoo` | Rolling window operations in `slidingWindow()` |
| `ggplot2` | All `plot_*()` visualization functions |
| `grDevices` | Color and device helpers used by the `plot_*()` functions |
| `methods` | S4 class system (`setClass`, `setValidity`, `setMethod`) |
| `stats` | Statistical utilities (p.adjust, model fitting) |
| `utils` | Utility functions |

## Suggests (optional dependencies)

These packages enable specific features but are not required for core functionality.

| Package | Required for | Notes |
|---|---|---|
| `methylKit` | `diffMethyl(method = "methylkit")` (default backend) | |
| `limma` | `diffMethyl(method = "limma")` and `diffMethyl(method = "quasi_f")` | |
| `clusterProfiler` | `enrichMethylation()` GO/KEGG ORA and GSEA | |
| `KEGGREST` | `buildKEGGTermGene()` and `buildKEGGGeneIDMap()` | Offline KEGG path |
| `org.EcK12.eg.db` | KEGG enrichment with E. coli | Use `::` syntax in examples |
| `AnnotationDbi` | Annotation database interface for enrichment | |
| `rtracklayer` | `loadAnnotation()` with GFF3 and BED files | |
| `Rsamtools` | BAM file reading for the Dorado parser (`.parseDorado()`) | Optional; `parse_dorado.R` guards it with `requireNamespace()` and errors with an install hint when absent |
| `Biostrings` | Genome as `DNAStringSet` | |
| `BSgenome` | `findMotifSites()` with BSgenome objects | |
| `patchwork` | Multi-panel plot composition | Optional; fallback behavior when absent |
| `curl` | Sentry envelope POST in error tracking | Only used when a Sentry DSN is configured; see [logging](systems--logging) |
| `lintr` | Linting changed R files | Used by the `r-lint` pre-commit hook (`dev/precommit.R lint`) |
| `DelayedArray` | DelayedArray assay support | |
| `tibble` | Tibble conversion utilities | |
| `scales` | Plot axis formatting | |
| `testthat` (>= 3.0.0) | Testing framework (edition 3) | |
| `BiocStyle` | Vignette styling | |
| `knitr` | Vignette builder | Listed as `VignetteBuilder` |
| `rmarkdown` | Vignette rendering | |

## Dependency policy

- No `tidyverse` or `dplyr` as a dependency. Use base R, Bioconductor APIs, or explicit narrow dependencies only.
- Where masks are known, use explicit namespace calls: `dplyr::rename()`, `S4Vectors::DataFrame()`, `GenomicRanges::findOverlaps()`.
- Prefer base `vapply()`/`lapply()` over superseded `map_dfr()`/`map_dbl()`.
- Suggested packages are not attached during R CMD check example evaluation. Use `::` syntax in examples that depend on suggested packages.
- `DESCRIPTION` is the package-first install/check contract, not a development-environment manifest. Developer-only tools (`styler`, `devtools`, `roxygen2`, `pkgdown`, `BiocCheck`, `languageserver`, `httpgd`) are kept out of `Imports`/`Suggests` and installed through the devcontainer, pre-commit setup, or dedicated CI workflows instead. See [`docs/adr/0005-keep-dev-tools-out-of-package-dependencies.md`](https://github.com/carl-stone/commaKit/blob/main/docs/adr/0005-keep-dev-tools-out-of-package-dependencies.md).

## Repository configuration

The `renv.lock` file pins all package versions for local development. `renv/settings.json` tracks `Imports`, `Depends`, `LinkingTo`, and `Suggests` as dependency fields, so the lockfile snapshots the full check-ready environment (including `Suggests`) rather than a separate gate-tool manifest. CI sets `RENV_CONFIG_AUTOLOADER_ENABLED: "FALSE"` because the Bioconductor Docker container provides the needed packages directly.

Repositories in `renv.lock`:

| Repository | URL |
|---|---|
| BioCsoft | `https://bioconductor.org/packages/3.22/bioc` |
| BioCann | `https://bioconductor.org/packages/3.22/data/annotation` |
| BioCexp | `https://bioconductor.org/packages/3.22/data/experiment` |
| BioCworkflows | `https://bioconductor.org/packages/3.22/workflows` |
| BioCbooks | `https://bioconductor.org/packages/3.22/books` |
| CRAN | `https://cloud.r-project.org` |

## Key source files

| File | Purpose |
|---|---|
| `DESCRIPTION` | Package metadata, Imports, Suggests |
| `renv.lock` | Pinned dependency versions (R 4.5.3, Bioc 3.22) |
| `R/commaKit-package.R` | Package-level imports and directives |

## See also

- [Configuration](reference--configuration) -- all config files
- [Getting started](overview--getting-started) -- installation instructions
- [Tooling](how-to-contribute--tooling) -- renv and CI details
