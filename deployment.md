# Deployment

commaKit uses GitHub Actions for continuous integration, package checking, documentation site deployment, R Markdown rendering, and agent-readiness/secret-scanning guardrails. Most CI runs in a Bioconductor Docker container for reproducibility.

## CI/CD overview

| Workflow | Trigger | Purpose |
|---|---|---|
| `R-CMD-check.yaml` | Push to main/master, pull requests | Run `R CMD check` (`check` job) plus a Bioconductor `BiocCheck` job |
| `style.yaml` | Push to main/master, pull requests | Fail if R source is not styler-formatted |
| `test-timing.yaml` | Push to main/master, pull requests | Report per-file test duration as an artifact |
| `pkgdown.yaml` | Push to main/master, pull requests, releases, manual | Build and deploy pkgdown site to GitHub Pages |
| `render-rmarkdown.yaml` | Push when `.Rmd` files change | Render R Markdown files and commit output |
| `agent-readiness.yaml` | Push to main/master, pull requests | Readiness guardrails plus gitleaks secret scan |
| `droid-wiki-refresh.yml` | Push to main | Regenerate and push the Factory wiki after each merge |

## R-CMD-check workflow

Runs `R CMD check` with `--no-manual` and `--compact-vignettes=gs+qpdf` on every push to `main`/`master` and on all pull requests.

- **Runner:** `ubuntu-latest` in `bioconductor/bioconductor_docker:RELEASE_3_22`
- **Tools installed:** `ghostscript`, `qpdf` for vignette compression
- **Action:** `r-lib/actions/check-r-package@v2`
- **Environment:** `GITHUB_PAT` from `secrets.GITHUB_TOKEN`, `R_KEEP_PKG_SOURCE: yes`, `RENV_CONFIG_AUTOLOADER_ENABLED: "FALSE"`
- **Snapshots:** Uploaded on failure

This workflow ensures the package passes R CMD check before merge. Do not weaken checks to make a PR pass. If a check is too broad or flaky, document the reason and narrow it deliberately.

The same `R-CMD-check.yaml` file also defines a second `BiocCheck` job for Bioconductor compliance:

- **Runner:** `ubuntu-latest` in `bioconductor/bioconductor_docker:RELEASE_3_22`
- **Dependencies:** `r-lib/actions/setup-r-dependencies@v2` with `extra-packages: bioc::BiocCheck, local::.` (BiocCheck is installed by the workflow rather than declared in `DESCRIPTION`)
- **Action:** runs `R CMD build --no-build-vignettes --no-manual`, then `BiocCheck::BiocCheck()` on the resulting tarball with `no-check-bioc-help = TRUE` and `quit-with-status = TRUE`

Splitting `BiocCheck` from the package-first `check` job keeps `DESCRIPTION` as the install/check contract while the tooling gate installs its own tools explicitly. See [Dependencies](reference--dependencies#dependency-policy) and ADR [`0005`](https://github.com/carl-stone/commaKit/blob/main/docs/adr/0005-keep-dev-tools-out-of-package-dependencies.md).

## Style and test-timing workflows

Two lighter workflows run alongside `R-CMD-check` on every push to `main`/`master` and on all pull requests, both in the same Bioconductor container:

- **`style.yaml`** installs `styler` and runs `styler::style_pkg(dry = "fail")`. The job fails if any R source file is not formatted to the tidyverse style guide (2-space indentation, 80-character lines). Run `Rscript -e "styler::style_pkg()"` locally before committing to avoid failures.
- **`test-timing.yaml`** runs `Rscript dev/test-timing.R`, which times each test file. It uploads `test-timing-report.csv` and the run log as a 30-day artifact and prints the 10 slowest files plus total test time to the job summary.

## pkgdown site deployment

The pkgdown site is built and deployed to GitHub Pages.

- **Runner:** `ubuntu-latest` in `bioconductor/bioconductor_docker:RELEASE_3_22`
- **Tools installed:** `rsync` for deployment
- **Build:** `pkgdown::build_site(new_process = FALSE, install = FALSE)` into `docs/_site`, then `file.create("docs/_site/.nojekyll")`
- **Deploy:** `JamesIves/github-pages-deploy-action@v4.5.0` to `gh-pages` branch, `docs/_site` folder
- **Deployment condition:** Only on non-PR events (push to main, releases, manual dispatch)
- **Concurrency:** Restricted for non-PR jobs to avoid overlapping deployments
- **Site URL:** `https://carl-stone.github.io/commaKit/`

The site is built into `docs/_site` (rather than overwriting `docs/`) so the generated pkgdown output stays separate from tracked `docs/` content such as ADRs and agent docs.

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

## Agent-readiness and secret scanning

The `agent-readiness.yaml` workflow runs two independent jobs on every push to `main`/`master` and on all pull requests, with the workflow scoped to `contents: read`.

- **`readiness-guards`** runs in `bioconductor/bioconductor_docker:RELEASE_3_22`. It configures git's `safe.directory` for the checkout, then runs `Rscript inst/scripts/readiness-checks.R all`, which fails the build on oversized files (default 5 MB, `COMMAKIT_MAX_FILE_BYTES`), `TODO`/`FIXME` markers that lack an issue reference, or broken local links in any `AGENTS.md`. See [Tooling](how-to-contribute--tooling#agent-readiness-checks).
- **`secret-scan`** runs on a plain `ubuntu-latest` runner with a full-history checkout (`fetch-depth: 0`) and uses `gitleaks/gitleaks-action@v3` (with `GITHUB_TOKEN`) to detect committed secrets across the history.

## Automatic dependency updates

`renovate.json` configures [Renovate](https://docs.renovatebot.com/) to open grouped dependency-update PRs for the `github-actions` and `dockerfile` managers only, leaving R packages to renv. It extends `config:recommended`, waits a `minimumReleaseAge` of 7 days, and labels PRs `type:admin`, `area:bioconductor`, and `priority:low`. See [Tooling](how-to-contribute--tooling#renovate).

## Automatic wiki refresh

The `droid-wiki-refresh.yml` workflow regenerates and pushes this documentation wiki after each merge to `main`.

- **Trigger:** Push to `main`
- **Steps:** Checkout (with `persist-credentials: false`), install the Factory Droid CLI via `curl -fsSL https://app.factory.ai/cli | sh`, configure `factory-droid[bot]` git identity plus a `url.insteadOf` token rewrite for pushing, then run `droid exec --auto high "/wiki"`
- **Secrets:** `FACTORY_API_KEY` and `GITHUB_TOKEN`
- **Permissions:** `contents: write` (so the bot can push wiki updates)

This runs outside the Bioconductor container because it only needs the Droid CLI, not the R toolchain.

## Bioconductor Docker container

The R-focused CI jobs (`R-CMD-check`, `style`, `test-timing`, `pkgdown`, `render-rmarkdown`, and the `readiness-guards` job in `agent-readiness`) use `bioconductor/bioconductor_docker:RELEASE_3_22`, providing:

- R 4.5.x (CI pinned to R 4.5 because S4Vectors C API breaks in R 4.6.0)
- Bioconductor 3.22
- Pre-installed Bioconductor dependencies
- Consistent, reproducible build environment

The `renv.lock` file pins R 4.5.3 and all package versions for local development consistency. The `droid-wiki-refresh` workflow and the `secret-scan` job in `agent-readiness` run on the plain `ubuntu-latest` runner because they only need the Droid CLI and gitleaks respectively, not the R toolchain.

## Key source files

| File | Purpose |
|---|---|
| `.github/workflows/R-CMD-check.yaml` | R CMD check CI |
| `.github/workflows/style.yaml` | styler formatting check |
| `.github/workflows/test-timing.yaml` | Test timing report and artifact |
| `.github/workflows/pkgdown.yaml` | pkgdown build and GitHub Pages deploy |
| `.github/workflows/render-rmarkdown.yaml` | R Markdown auto-rendering |
| `.github/workflows/agent-readiness.yaml` | Readiness guards + gitleaks secret scan |
| `.github/workflows/droid-wiki-refresh.yml` | Automatic wiki regeneration and push on push to `main` |
| `inst/scripts/readiness-checks.R` | Readiness guardrail script run by CI and pre-commit |
| `renovate.json` | Renovate dependency-update configuration |
| `_pkgdown.yml` | pkgdown site configuration |
| `renv.lock` | Dependency lock file |

## See also

- [Tooling](how-to-contribute--tooling) -- development tools and CI details
- [Configuration](reference--configuration) -- all config files
- [Development workflow](how-to-contribute--development-workflow) -- branch and PR process
