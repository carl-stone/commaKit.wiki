# Tooling

This page lists the build, check, formatting, and automation tooling for commaKit. For the release and pkgdown side, see [deployment](deployment).

## Build and check toolchain

| Tool | Role |
|---|---|
| `devtools` | Run tests, regenerate docs, and run `R CMD check` (`devtools::test()`, `devtools::document()`, `devtools::check()`). |
| `roxygen2` 8.0.0 | Generate `man/*.Rd` and `NAMESPACE` from roxygen comments. Never hand-edit generated `man/*.Rd`. |
| `styler` | Apply the tidyverse style guide (2-space indentation, 80-character line width). Run `Rscript -e "styler::style_pkg()"` before committing. |
| `lintr` | Lint R sources against the `.lintr` config (2-space indent, 80-char width; `renv`, `man`, and `docs` excluded). |
| `BiocCheck` | Enforce Bioconductor package conventions on top of `R CMD check`. |

## Reproducible dependencies with renv

The project uses `renv` for reproducible dependencies. `renv.lock` records the exact package versions, and CI restores from it. Keep CI aligned with the R version and dependency expectations documented in `dev/README.md` and `renv.lock`. The `.lintr` config excludes the `renv` library directory.

## Pre-commit hooks

`.pre-commit-config.yaml` installs `pre-commit` and `pre-push` hooks backed by `dev/precommit.R`:

| Hook | Stage | Action |
|---|---|---|
| `r-style` | pre-commit | `Rscript dev/precommit.R style` runs `styler` in dry "fail" mode on changed R files. |
| `r-lint` | pre-commit | `Rscript dev/precommit.R lint` runs `lintr` on changed R files (or the whole package if `.lintr` changed). |
| `readiness-large-files` | pre-commit | Blocks oversized repository files. |
| `readiness-debt-markers` | pre-commit | Requires issue links for debt markers. |
| `readiness-agents-links` | pre-commit | Validates `AGENTS.md` local links. |
| `readiness-code-quality` | pre-commit | Enforces repository code-quality budgets. |
| `r-tests` | pre-push | `Rscript dev/precommit.R test` runs `devtools::test()` before a push. |

The readiness hooks are driven by `inst/scripts/readiness-checks.R`. The minimum `pre-commit` version is 3.2.0.

## Matching CI locally

CI pins R 4.5 (Bioconductor 3.22) because R 4.6.0 breaks S4Vectors (see [debugging](how-to-contribute--debugging)). Use the devcontainer or `dev/run-r-4.5.sh` to run against the same R version CI uses, so check results match before you push.

## GitHub Actions workflows

The workflows in `.github/workflows/` are:

| Workflow | Purpose |
|---|---|
| `R-CMD-check.yaml` | Runs `R CMD check` and a `BiocCheck` job. |
| `style.yaml` | Enforces `styler`/`lintr` formatting. |
| `test-coverage.yaml` | Measures test coverage. |
| `test-stability.yaml` | Checks test stability across runs. |
| `test-timing.yaml` | Runs per-file timing and uploads a timing artifact. |
| `build-performance.yaml` | Tracks build and performance metrics. |
| `pkgdown.yaml` | Builds the pkgdown documentation site. |
| `render-rmarkdown.yaml` | Renders R Markdown sources such as `README.Rmd`. |
| `release-drafter.yaml` | Drafts release notes from merged PRs. |
| `agent-readiness.yaml` | Runs the agent-readiness checks. |
| `repository-hygiene.yaml` | Enforces repository hygiene guardrails. |
| `security-review.yaml` | Runs the security review. |
| `droid-wiki-refresh.yml` | Refreshes the droid wiki. |

Do not weaken a check to make a PR pass. If a check is too broad or flaky, document the reason and narrow it deliberately. For workflow edits, parse or lint the YAML locally and use `gh workflow list` or `gh run list` where possible. See [development workflow](how-to-contribute--development-workflow) for how these checks fit the PR cycle.
