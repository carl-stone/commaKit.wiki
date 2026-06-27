# Tooling

commaKit uses a standard R/Bioconductor toolchain: devtools for development, roxygen2 for documentation, lintr and styler for style, pre-commit for local quality gates, renv for dependency locking, Renovate for automated dependency updates, and GitHub Actions for CI. A set of agent-readiness guardrails (oversized-file, debt-marker, and `AGENTS.md` link checks, plus secret scanning) runs both as pre-commit hooks and in CI.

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

## styler

`styler` formats R source to the tidyverse style guide (2-space indentation, 80-character lines), complementing `lintr`'s checks. Run it before committing:

```bash
Rscript -e "styler::style_pkg()"
```

The `style.yaml` CI workflow runs `styler::style_pkg(dry = "fail")` on every push to `main`/`master` and on all pull requests, so a PR fails if any R source file is not formatted. `styler` is a developer-only tool, so it is intentionally not declared in `DESCRIPTION`; it is installed by the `style.yaml` workflow itself and by the devcontainer's `.devcontainer/setup.R`. See [Dependencies](reference--dependencies#dependency-policy) and ADR [`0005`](https://github.com/carl-stone/commaKit/blob/main/docs/adr/0005-keep-dev-tools-out-of-package-dependencies.md).

## pre-commit hooks

`.pre-commit-config.yaml` defines six local [pre-commit](https://pre-commit.com/) hooks that run styler, lintr, the agent-readiness guardrails, and the test suite before code leaves a developer's machine. The config requires `pre-commit >= 3.2.0` and installs both `pre-commit` and `pre-push` hook types (`default_install_hook_types: [pre-commit, pre-push]`).

| Hook id | Stage | Entry | Scope |
|---|---|---|---|
| `r-style` | pre-commit | `Rscript dev/precommit.R style` | Changed `R`/`Rmd` files under `R/`, `tests/`, `vignettes/`, `data-raw/`, `dev/`, plus `README.Rmd` and `.Rprofile` |
| `r-lint` | pre-commit | `Rscript dev/precommit.R lint` | Same file set as `r-style`, plus `.lintr` |
| `readiness-large-files` | pre-commit | `Rscript inst/scripts/readiness-checks.R large-files` | Always runs (`always_run: true`, `pass_filenames: false`) |
| `readiness-debt-markers` | pre-commit | `Rscript inst/scripts/readiness-checks.R debt-markers` | Always runs |
| `readiness-agents-links` | pre-commit | `Rscript inst/scripts/readiness-checks.R agents-links` | Always runs |
| `r-tests` | pre-push | `Rscript dev/precommit.R test` | Always runs (`always_run: true`, `pass_filenames: false`) |

All three hooks dispatch to a single runner script, `dev/precommit.R`, which takes a subcommand (`style`, `lint`, or `test`) and an optional list of files:

- `style` calls `styler::style_file()` on the changed R files with `dry = "fail"` (or `styler::style_pkg(dry = "fail")` when no specific files are passed), so an unformatted file fails the commit instead of being silently rewritten.
- `lint` runs `lintr::lint()` on the changed R files, or `lintr::lint_package()` when the `.lintr` config itself changed, and exits non-zero if any lint is reported.
- `test` runs `devtools::test()` on push.

Each subcommand checks that its required package (`styler`, `lintr`, or `devtools`) is installed via a `require_package()` helper and exits with a clear message if a development dependency is missing. `lintr` is listed in `Suggests`, while the developer-only tools `styler` and `devtools` are provided by the devcontainer and CI rather than declared in `DESCRIPTION`.

Enable the hooks locally with:

```bash
pre-commit install --install-hooks
```

The hooks mirror what CI enforces (`style.yaml` for formatting, `R-CMD-check.yaml` for tests, `agent-readiness.yaml` for the readiness guards), catching the same issues before a PR is opened. `.pre-commit-config.yaml` is excluded from the built package via `.Rbuildignore`.

## Agent-readiness checks

`inst/scripts/readiness-checks.R` is a standalone Rscript that enforces repository hygiene rules useful for human and agent contributors alike. It runs three checks against the git index (`git ls-files --cached --others --exclude-standard`), and `readiness_run()` dispatches `all` (the default), or any subset, of:

| Check | Function | Rule |
|---|---|---|
| `large-files` | `readiness_check_large_files()` | Fails if any tracked/added file exceeds `COMMAKIT_MAX_FILE_BYTES` (default 5 MB) |
| `debt-markers` | `readiness_check_debt_markers()` | Fails on `TODO`/`FIXME` markers in text files that do not reference an issue (`#123`, `ABC-123`, or a GitHub issues URL) |
| `agents-links` | `readiness_check_agents_links()` | Fails if any `AGENTS.md` contains a local markdown link whose target file is missing |

The script resolves the repository root via `git rev-parse --show-toplevel` (falling back to `GITHUB_WORKSPACE` or the current `.git` directory), and only inspects text files under 1 MB to keep scans fast. It runs both as the three `readiness-*` pre-commit hooks and as the `readiness-guards` job in `agent-readiness.yaml`.

## renv

Dependency management uses renv with `renv.lock` pinning:

- R version 4.5.3
- Bioconductor 3.22 (RELEASE_3_22)
- BioCsoft, BioCann, BioCexp, BioCworkflows, BioCbooks, and CRAN repositories

`RENV_CONFIG_AUTOLOADER_ENABLED` is set to `"FALSE"` in CI workflows.

## Renovate

`renovate.json` configures automated dependency-update PRs through [Renovate](https://docs.renovatebot.com/). It extends `config:recommended` but narrows the scope to two managers, `github-actions` and `dockerfile`, so Renovate only proposes bumps for CI action versions and the Bioconductor container image, not R packages (which renv pins). A `minimumReleaseAge` of 7 days avoids brand-new releases, updates are labelled `type:admin`, `area:bioconductor`, and `priority:low`, and the two managers are grouped into "GitHub Actions dependencies" and "Container image dependencies" PRs. `renovate.json` is excluded from the built package via `.Rbuildignore`.

## GitHub Actions CI

Seven workflows run in `.github/workflows/`. The R workflows use the `bioconductor/bioconductor_docker:RELEASE_3_22` container on `ubuntu-latest`.

### R-CMD-check.yaml

Runs on push to `main`/`master` and on all pull requests. The `check` job executes `R CMD check` with `--no-manual` and `--compact-vignettes=gs+qpdf`, installs `ghostscript` and `qpdf` for vignette compression, and uses `r-lib/actions/check-r-package@v2`. A second `BiocCheck` job in the same workflow installs `bioc::BiocCheck` (via `setup-r-dependencies`, not `DESCRIPTION`), runs `R CMD build --no-build-vignettes --no-manual`, then `BiocCheck::BiocCheck()` on the tarball with `quit-with-status = TRUE` to gate Bioconductor compliance.

### style.yaml

Runs on push to `main`/`master` and on all pull requests. Installs `styler` and runs `styler::style_pkg(dry = "fail")`, failing the job when any R source file is not formatted to the tidyverse style guide.

### test-timing.yaml

Runs on push to `main`/`master` and on all pull requests. Runs `Rscript dev/test-timing.R` to time each test file, uploads `test-timing-report.csv` and the run output as a 30-day artifact, and prints the 10 slowest files plus total test time to the job summary.

### pkgdown.yaml

Runs on push to `main`/`master`, pull requests, releases, and manual dispatch. Builds the pkgdown site with `pkgdown::build_site()` into `docs/_site` (then adds a `.nojekyll` file) and deploys that folder to GitHub Pages (`gh-pages` branch) using `JamesIves/github-pages-deploy-action@v4.5.0`. Building into `docs/_site` keeps the generated site separate from tracked `docs/` content. Deployment only happens on non-PR events. The site URL is `https://carl-stone.github.io/commaKit/`.

### render-rmarkdown.yaml

Runs on push when `.Rmd` files change. Renders changed R Markdown files (currently `README.Rmd`) and commits the generated `.md` output back to the repo. Uses `fetch-depth: 0` to diff against the previous commit.

### agent-readiness.yaml

Runs on push to `main`/`master` and on all pull requests. The `readiness-guards` job runs `Rscript inst/scripts/readiness-checks.R all` inside the Bioconductor container (after configuring git's `safe.directory`), enforcing the oversized-file, debt-marker, and `AGENTS.md` link rules. A separate `secret-scan` job runs `gitleaks/gitleaks-action@v3` with a full-history checkout (`fetch-depth: 0`) to catch committed secrets. The workflow requests only `contents: read` permissions.

### droid-wiki-refresh.yml

Runs on push to `main`. Installs the Factory Droid CLI, configures `factory-droid[bot]` push credentials (using `GITHUB_TOKEN` and a `url.insteadOf` rewrite), and runs `droid exec --auto high "/wiki"` (using `FACTORY_API_KEY`) to regenerate and push this wiki automatically after each merge. The workflow requests `contents: write` so the bot can push wiki updates.

### `_pkgdown.yml`

Minimal pkgdown configuration:

```yaml
url: https://carl-stone.github.io/commaKit/
template:
  bootstrap: 5
```

## Bioconductor Docker container

The R-focused CI jobs use `bioconductor/bioconductor_docker:RELEASE_3_22`, which provides (`droid-wiki-refresh` and `agent-readiness.yaml`'s `secret-scan` job run on a plain `ubuntu-latest` runner):

- R 4.5.x
- Bioconductor 3.22
- Pre-installed Bioconductor dependencies
- Consistent build environment

## Key source files

| File | Purpose |
|---|---|
| `.github/workflows/R-CMD-check.yaml` | R CMD check CI |
| `.github/workflows/style.yaml` | styler formatting check (`style_pkg(dry = "fail")`) |
| `.github/workflows/test-timing.yaml` | Per-file test timing report and artifact |
| `.github/workflows/pkgdown.yaml` | pkgdown site build and deploy |
| `.github/workflows/render-rmarkdown.yaml` | R Markdown rendering |
| `.github/workflows/agent-readiness.yaml` | Readiness guards + gitleaks secret scan |
| `.github/workflows/droid-wiki-refresh.yml` | Automatic wiki regeneration and push on push to `main` |
| `inst/scripts/readiness-checks.R` | Large-file, debt-marker, and AGENTS.md link guardrails |
| `dev/test-timing.R` | Test timing script run by CI and locally |
| `.pre-commit-config.yaml` | pre-commit hook definitions (style, lint, readiness, test) |
| `dev/precommit.R` | Runner script for the style/lint/test pre-commit hooks |
| `.lintr` | Linter configuration |
| `_pkgdown.yml` | pkgdown site configuration |
| `renovate.json` | Renovate config for GitHub Actions and Dockerfile updates |
| `renv.lock` | Dependency lock file (R 4.5.3, Bioc 3.22) |
| `DESCRIPTION` | Package metadata and dependencies |

## See also

- [Configuration](reference--configuration) -- all config files in detail
- [Dependencies](reference--dependencies) -- full package dependency list
- [Deployment](deployment) -- CI/CD and site deployment
- [Development workflow](how-to-contribute--development-workflow) -- branch, code, test, PR cycle
