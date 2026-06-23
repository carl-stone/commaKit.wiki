# Tooling

commaKit uses a standard R/Bioconductor toolchain: devtools for development, roxygen2 for documentation, lintr for style, renv for dependency locking, and GitHub Actions for CI.

## devtools workflow

devtools is the primary interface for package development:

```bash
# Install the package locally
Rscript -e "devtools::install()"

# Run tests
Rscript -e "devtools::test()"

# Regenerate Rd files from roxygen
Rscript -e "devtools::document()"

# Build README from README.Rmd
Rscript -e "devtools::build_readme()"

# Run R CMD check
Rscript -e "devtools::check(build_args = c('--no-build-vignettes'))"

# Full check
Rscript -e "devtools::check()"
```

## roxygen2

Documentation is written as roxygen comments in `R/*.R` files and generated into `man/*.Rd` by `devtools::document()`. The package uses roxygen2 version 8.0.0 with markdown enabled (`Roxygen: list(markdown = TRUE)` in `DESCRIPTION`).

Rules:
- Never hand-edit `man/*.Rd` files. Always regenerate from roxygen.
- Every exported function needs `@param`, `@return`, `@examples`, and `@export`.
- Examples that require external files, databases, internet, or heavy data use `\dontrun{}`, not `\donttest{}`.
- Roxygen edits in `R/*.R` must commit generated `man/*.Rd` changes in the same commit.

## lintr

Style is enforced by `.lintr` with these settings:

| Linter | Setting |
|---|---|
| `indentation_linter` | 2-space indent |
| `line_length_linter` | 80 characters |
| `object_name_linter` | `snake_case`, `camelCase`, `dotted.case`, `symbols`; internal functions use `.` prefix |
| `object_usage_linter` | Disabled |

Exclusions: `renv`, `man`, `docs`.

## renv

Dependency management uses renv with `renv.lock` pinning:

- R version 4.5.3
- Bioconductor 3.22 (RELEASE_3_22)
- BioCsoft, BioCann, BioCexp, BioCworkflows, BioCbooks, and CRAN repositories

`RENV_CONFIG_AUTOLOADER_ENABLED` is set to `"FALSE"` in CI workflows.

## GitHub Actions CI

Three workflows run in `.github/workflows/`, all using the `bioconductor/bioconductor_docker:RELEASE_3_22` container on `ubuntu-latest`.

### R-CMD-check.yaml

Runs on push to `main`/`master` and on all pull requests. Executes `R CMD check` with `--no-manual` and `--compact-vignettes=gs+qpdf`. Installs `ghostscript` and `qpdf` for vignette compression. Uses `r-lib/actions/check-r-package@v2`.

### pkgdown.yaml

Runs on push to `main`/`master`, pull requests, releases, and manual dispatch. Builds the pkgdown site and deploys to GitHub Pages (`gh-pages` branch) using `JamesIves/github-pages-deploy-action@v4.5.0`. Deployment only happens on non-PR events. The site URL is `https://carl-stone.github.io/commaKit/`.

### render-rmarkdown.yaml

Runs on push when `.Rmd` files change. Renders changed R Markdown files (currently `README.Rmd`) and commits the generated `.md` output back to the repo. Uses `fetch-depth: 0` to diff against the previous commit.

### `_pkgdown.yml`

Minimal pkgdown configuration:

```yaml
url: https://carl-stone.github.io/commaKit/
template:
  bootstrap: 5
```

## Bioconductor Docker container

All CI workflows use `bioconductor/bioconductor_docker:RELEASE_3_22`, which provides:

- R 4.5.x
- Bioconductor 3.22
- Pre-installed Bioconductor dependencies
- Consistent build environment

## Key source files

| File | Purpose |
|---|---|
| `.github/workflows/R-CMD-check.yaml` | R CMD check CI |
| `.github/workflows/pkgdown.yaml` | pkgdown site build and deploy |
| `.github/workflows/render-rmarkdown.yaml` | R Markdown rendering |
| `.lintr` | Linter configuration |
| `_pkgdown.yml` | pkgdown site configuration |
| `renv.lock` | Dependency lock file (R 4.5.3, Bioc 3.22) |
| `DESCRIPTION` | Package metadata and dependencies |

## See also

- [Configuration](reference--configuration) -- all config files in detail
- [Dependencies](reference--dependencies) -- full package dependency list
- [Deployment](deployment) -- CI/CD and site deployment
- [Development workflow](how-to-contribute--development-workflow) -- branch, code, test, PR cycle
