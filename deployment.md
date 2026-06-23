# Deployment

commaKit uses GitHub Actions for continuous integration, package checking, documentation site deployment, and R Markdown rendering. All CI runs in a Bioconductor Docker container for reproducibility.

## CI/CD overview

| Workflow | Trigger | Purpose |
|---|---|---|
| `R-CMD-check.yaml` | Push to main/master, pull requests | Run `R CMD check` on the package |
| `pkgdown.yaml` | Push to main/master, pull requests, releases, manual | Build and deploy pkgdown site to GitHub Pages |
| `render-rmarkdown.yaml` | Push when `.Rmd` files change | Render R Markdown files and commit output |

## R-CMD-check workflow

Runs `R CMD check` with `--no-manual` and `--compact-vignettes=gs+qpdf` on every push to `main`/`master` and on all pull requests.

- **Runner:** `ubuntu-latest` in `bioconductor/bioconductor_docker:RELEASE_3_22`
- **Tools installed:** `ghostscript`, `qpdf` for vignette compression
- **Action:** `r-lib/actions/check-r-package@v2`
- **Environment:** `GITHUB_PAT` from `secrets.GITHUB_TOKEN`, `R_KEEP_PKG_SOURCE: yes`, `RENV_CONFIG_AUTOLOADER_ENABLED: "FALSE"`
- **Snapshots:** Uploaded on failure

This workflow ensures the package passes R CMD check before merge. Do not weaken checks to make a PR pass. If a check is too broad or flaky, document the reason and narrow it deliberately.

## pkgdown site deployment

The pkgdown site is built and deployed to GitHub Pages.

- **Runner:** `ubuntu-latest` in `bioconductor/bioconductor_docker:RELEASE_3_22`
- **Tools installed:** `rsync` for deployment
- **Build:** `pkgdown::build_site_github_pages(new_process = FALSE, install = FALSE)`
- **Deploy:** `JamesIves/github-pages-deploy-action@v4.5.0` to `gh-pages` branch, `docs` folder
- **Deployment condition:** Only on non-PR events (push to main, releases, manual dispatch)
- **Concurrency:** Restricted for non-PR jobs to avoid overlapping deployments
- **Site URL:** `https://carl-stone.github.io/commaKit/`

The `_pkgdown.yml` configuration is minimal:

```yaml
url: https://carl-stone.github.io/commaKit/
template:
  bootstrap: 5
```

## R Markdown rendering

The `render-rmarkdown.yaml` workflow automatically renders changed `.Rmd` files (currently `README.Rmd`) and commits the generated `.md` output back to the repository.

- **Runner:** `ubuntu-latest` in `bioconductor/bioconductor_docker:RELEASE_3_22`
- **Trigger:** Push when `**.Rmd` or the workflow file itself changes
- **Checkout:** `fetch-depth: 0` for full git history to diff against previous commit
- **Render:** `rmarkdown::render()` on each changed `.Rmd` file
- **Commit:** Generated `.md` files committed with message "Re-build Rmarkdown files"

This keeps `README.md` in sync with `README.Rmd` automatically.

## Bioconductor Docker container

All three workflows use `bioconductor/bioconductor_docker:RELEASE_3_22`, providing:

- R 4.5.x (CI pinned to R 4.5 because S4Vectors C API breaks in R 4.6.0)
- Bioconductor 3.22
- Pre-installed Bioconductor dependencies
- Consistent, reproducible build environment

The `renv.lock` file pins R 4.5.3 and all package versions for local development consistency.

## Key source files

| File | Purpose |
|---|---|
| `.github/workflows/R-CMD-check.yaml` | R CMD check CI |
| `.github/workflows/pkgdown.yaml` | pkgdown build and GitHub Pages deploy |
| `.github/workflows/render-rmarkdown.yaml` | R Markdown auto-rendering |
| `_pkgdown.yml` | pkgdown site configuration |
| `renv.lock` | Dependency lock file |

## See also

- [Tooling](how-to-contribute--tooling) -- development tools and CI details
- [Configuration](reference--configuration) -- all config files
- [Development workflow](how-to-contribute--development-workflow) -- branch and PR process
