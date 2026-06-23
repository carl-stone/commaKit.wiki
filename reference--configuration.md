# Configuration

commaKit is configured through standard R/Bioconductor files plus project-specific settings. This page documents each configuration file and its purpose.

## DESCRIPTION

The `DESCRIPTION` file defines package metadata, dependencies, and Bioconductor compatibility.

| Field | Value |
|---|---|
| Package | `commaKit` |
| Title | Comparative Microbial Methylomics Analysis Kit |
| Version | `0.2.0` |
| R | `>= 4.3.0` |
| CI target | R 4.5 |
| License | MIT + file LICENSE |
| URL | `https://github.com/carl-stone/commaKit`, `https://carl-stone.github.io/commaKit/` |
| BugReports | `https://github.com/carl-stone/commaKit/issues` |
| Encoding | UTF-8 |
| Roxygen | `list(markdown = TRUE)` |
| Config/roxygen2/version | 8.0.0 |
| Config/testthat/edition | 3 |
| VignetteBuilder | knitr |
| LazyData | false |
| biocViews | Sequencing, Epigenetics, Coverage, DifferentialMethylation, GenomeAnnotation, DataImport, Visualization |

The `Collate` field controls the load order of all 37 R source files, starting with `commaKit-package.R` and the class/constructor files.

## _pkgdown.yml

Minimal pkgdown configuration for the documentation site:

```yaml
url: https://carl-stone.github.io/commaKit/
template:
  bootstrap: 5
```

The site is built and deployed by `.github/workflows/pkgdown.yaml`.

## .lintr

Style enforcement configuration:

| Linter | Setting |
|---|---|
| `indentation_linter` | 2-space indent |
| `line_length_linter` | 80 characters |
| `object_name_linter` | `snake_case`, `camelCase`, `dotted.case`, `symbols`; internal functions match `^\\.[A-Za-z][A-Za-z0-9._]*$` |
| `object_usage_linter` | Disabled (NULL) |
| Encoding | UTF-8 |

Exclusions: `renv`, `man`, `docs`.

## .Rbuildignore

Excludes non-package files from R CMD check/build. Notable patterns:

```text
^renv$
^renv\.lock$
^commaKit\.Rproj$
^\.Rproj\.user$
^\.lintr$
^\.github$
^data-raw$
^dev$
^docs$
^_pkgdown\.yml$
^CLAUDE\.md$
^.*AGENTS\.md$
^\.codex$
^\.letta$
^\.lteams$
```

This keeps agent state, knowledge bundles, development scripts, and CI config out of the built package tarball.

## .Rprofile

The project `.Rprofile` sets up the renv environment for local development. It is excluded from the package build via `.Rbuildignore`.

## renv.lock

Pins the complete dependency tree for reproducible local development:

| Field | Value |
|---|---|
| R version | 4.5.3 |
| Bioconductor version | 3.22 (RELEASE_3_22) |
| Repositories | BioCsoft, BioCann, BioCexp, BioCworkflows, BioCbooks, CRAN |

The lock file contains exact package versions for all dependencies. CI sets `RENV_CONFIG_AUTOLOADER_ENABLED: "FALSE"` to avoid auto-restoring during CI runs (the Bioconductor Docker container provides the needed packages).

## Key source files

| File | Purpose |
|---|---|
| `DESCRIPTION` | Package metadata, dependencies, Bioconductor views |
| `_pkgdown.yml` | pkgdown site configuration |
| `.lintr` | Linter configuration |
| `.Rbuildignore` | Build exclusion patterns |
| `renv.lock` | Dependency lock file (R 4.5.3, Bioc 3.22) |

## See also

- [Dependencies](reference--dependencies) -- full package dependency list
- [Tooling](how-to-contribute--tooling) -- development tools and CI
- [Deployment](deployment) -- CI/CD and site deployment
