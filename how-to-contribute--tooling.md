# Tooling

commaKit is a standard R/Bioconductor package built with `devtools` and
roxygen2. The toolchain handles formatting, linting, doc generation,
readiness checks, and CI.

## Build and validation commands

```bash
Rscript -e "devtools::test()"                                        # tests
Rscript -e "devtools::test(filter = 'diffMethyl')"                   # filtered
Rscript -e "testthat::test_file('tests/testthat/test-annotateSites.R')"  # one file
Rscript dev/test-timing.R                                            # per-file timing
Rscript -e "devtools::document()"                                    # regenerate man/*.Rd
Rscript -e "styler::style_pkg()"                                     # format
Rscript -e "devtools::check(build_args = c('--no-build-vignettes'))" # fast check
Rscript -e "devtools::check()"                                       # full check
```

Run `styler::style_pkg()` before committing. CI enforces the tidyverse style
guide with 2-space indentation and 80-character line width. Escalate from
targeted tests to `devtools::document()` (for roxygen edits) to full
`devtools::check()` (for API, dependency, or metadata changes).

## Formatting and linting

- **styler** formats R source to the tidyverse style. Run
  `styler::style_pkg()` before every commit.
- **lintr** lints via `.lintr` at the repo root. The config sets
  2-space indentation, an 80-character line width, and accepts
  `snake_case`, `camelCase`, `dotted.case`, and `symbols` object names, plus
  the internal `^\.[A-Za-z]...` prefix pattern.

## Pre-commit hooks

The repo ships a tracked pre-commit config at `.pre-commit-config.yaml` and a
dispatch script at `dev/precommit.R`. Install the hooks locally:

```bash
git config core.hooksPath dev/hooks
```

The hooks run on `pre-commit` and `pre-push`:

| Hook | Stage | What it checks |
|---|---|---|
| `r-style` | pre-commit | Styler formatting on staged R/Rmd files |
| `r-lint` | pre-commit | lintr on staged R/Rmd files |
| `roxygen-generated-docs` | pre-commit | `man/*.Rd` is current with `R/*.R` roxygen |
| `rmarkdown-rendered` | pre-commit | `README.md` is current with `README.Rmd` |
| `readiness-large-files` | pre-commit | Blocks oversized files |
| `readiness-debt-markers` | pre-commit | TODO/FIXME/HACK require an issue link |
| `readiness-agents-links` | pre-commit | `AGENTS.md` local links are valid |
| `readiness-code-quality` | pre-commit | Enforces code-quality budgets |
| `r-tests` | pre-push | Runs `devtools::test()` before push |
| `r-test-timing` | pre-push | Runs `dev/test-timing.R` for per-file test duration before push |

The `pre-push` stage runs both `r-tests` and `r-test-timing`, so a push
exercises the full suite and records per-file timing. Do not bypass the
`pre-push` hook.

## CI workflows

Thirteen workflows live in `.github/workflows/`:

| Workflow | Purpose |
|---|---|
| `R-CMD-check.yaml` | Full `R CMD check` on R 4.5 across OSes |
| `test-coverage.yaml` | Test coverage report |
| `test-stability.yaml` | Repeated runs to catch flaky tests |
| `test-timing.yaml` | Per-file test duration, uploaded as artifact |
| `build-performance.yaml` | Build and install timing |
| `lintr.yaml` | Lint on CI |
| `style.yaml` | Styler formatting check |
| `render-rmarkdown.yaml` | Render README and vignettes |
| `pkgdown.yaml` | Build and deploy the docs site |
| `release-drafter.yaml` | Auto-draft GitHub release notes |
| `repository-hygiene.yaml` | AGENTS.md links, file sizes, debt markers |
| `security-review.yaml` | Security review of dependencies |
| `droid-wiki-refresh.yml` | Refresh this wiki on schedule |

CI is pinned to R 4.5 because the S4Vectors C API breaks under R 4.6.0
(gotcha G-002). See [Debugging](how-to-contribute--debugging).

## Roxygen and generated docs

`Config/roxygen2/version` is 8.0.0 with `Roxygen: list(markdown = TRUE)`.
Generated files (`man/*.Rd`, `NAMESPACE`, `README.md`) must travel with their
sources in the same commit. Never hand-edit `man/*.Rd`; run
`devtools::document()` after roxygen changes.

## Related

- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Development workflow](how-to-contribute--development-workflow)
- [Testing](how-to-contribute--testing)
