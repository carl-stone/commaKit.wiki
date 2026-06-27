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

The `Collate` field controls the load order of all 38 R source files, starting with `commaKit-package.R`, then `logger.R`, then the class/constructor files. `logger.R` loads early so its `.comma_*` helpers exist before the constructor uses them.

## Runtime options

commaKit has no analysis tuning options (all analysis parameters are function arguments), but it does expose an opt-in observability layer through R options and environment variables read by `R/logger.R`. All are off by default. See [logging and error tracking](systems--logging) for behavior.

| Option | Environment variable | Default | Purpose |
|---|---|---|---|
| `commaKit.log` | `COMMAKIT_LOG` | `FALSE` | Enable structured JSON log events (truthy: `1`, `true`, `yes`, `json`, `structured`) |
| `commaKit.log.connection` | -- | `stdout()` | Connection that JSON log lines are written to |
| `commaKit.error_tracking` | `COMMAKIT_ERROR_TRACKING` | `FALSE` | Enable breadcrumb capture and error events |
| `commaKit.sentry.dsn` | `COMMAKIT_SENTRY_DSN` / `SENTRY_DSN` | unset | Sentry DSN; presence alone enables error tracking |
| `commaKit.error_tracking.reporter` | -- | unset | In-process function receiving error event payloads |
| `commaKit.error_tracking.events` | -- | `list()` | Bounded buffer of recent captured events |
| `commaKit.error_tracking.breadcrumbs` | -- | `list()` | Bounded breadcrumb ring buffer |
| `commaKit.error_tracking.max_breadcrumbs` | -- | `50` | Breadcrumb buffer size |
| `commaKit.error_tracking.max_events` | -- | `25` | Stored-event buffer size |
| `commaKit.error_tracking.user` | `COMMAKIT_USER_ID` / `..._EMAIL` / `..._NAME` | unset | User context attached to events |
| `commaKit.error_tracking.release` | `SENTRY_RELEASE` | `commaKit@<version>` | Release tag on events |
| `commaKit.error_tracking.environment` | `COMMAKIT_ENVIRONMENT` / `SENTRY_ENVIRONMENT` | `production` | Environment tag on events |
| `commaKit.error_tracking.timeout` | `COMMAKIT_ERROR_TRACKING_TIMEOUT` | `2` | Sentry POST read timeout (seconds) |
| `commaKit.error_tracking.connect_timeout` | `COMMAKIT_ERROR_TRACKING_CONNECT_TIMEOUT` | `1` | Sentry POST connect timeout (seconds) |

These options are also documented in the package-level help (`R/commaKit-package.R`, "Package options").

When error tracking is enabled, sensitive context fields are scrubbed before any event leaves the process. `R/logger.R` redacts values whose names match patterns such as `password`, `token`, `secret`, `dsn`, `authorization`, `cookie`, and `email`, replacing them with `[REDACTED]`. See [logging and error tracking](systems--logging#sensitive-field-redaction).

## .env.example

`.env.example` is a checked-in template listing the environment variables the observability layer reads. Developers copy it to `.env` (ignored by git and excluded from the build) and fill in values for local runs. The variables mirror the runtime options above:

```text
COMMAKIT_LOG=false
COMMAKIT_ERROR_TRACKING=false
COMMAKIT_SENTRY_DSN=
COMMAKIT_ERROR_TRACKING_TIMEOUT=2
COMMAKIT_ERROR_TRACKING_CONNECT_TIMEOUT=1
COMMAKIT_ENVIRONMENT=development
COMMAKIT_USER_ID=
COMMAKIT_USER_EMAIL=
COMMAKIT_USER_NAME=
```

`.gitignore` ignores `.env` and `.env.*` while keeping `.env.example` tracked (`!.env.example`), and `.Rbuildignore` excludes both `.env` files from the package tarball. The user-identity values (`COMMAKIT_USER_EMAIL` in particular) are exactly the kind of field the logger redacts before shipping events.

## renovate.json

`renovate.json` configures Renovate to open dependency-update PRs for GitHub Actions and Dockerfile images only. It extends `config:recommended`, restricts `enabledManagers` to `github-actions` and `dockerfile`, enforces a `minimumReleaseAge` of `7 days`, labels PRs `type:admin`/`area:bioconductor`/`priority:low`, and groups the two managers into separate PRs. R package versions stay pinned by `renv.lock` rather than Renovate. The file is excluded from the build via `.Rbuildignore`.

## _pkgdown.yml

Minimal pkgdown configuration for the documentation site:

```yaml
url: https://carl-stone.github.io/commaKit/
template:
  bootstrap: 5
destination: docs/_site
```

The `destination: docs/_site` line keeps generated site output separate from tracked `docs/` content (ADRs and agent docs). The site is built and deployed by `.github/workflows/pkgdown.yaml`.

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
^\.pre-commit-config\.yaml$
^\.env($|\.)
^\.env\.example$
^renovate\.json$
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
^test-timing-report\.csv$
^test-timing-output\.txt$
```

This keeps agent state, knowledge bundles, development scripts, CI config, local `.env` files, the Renovate config, and the test-timing report artifacts out of the built package tarball.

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
| `R/commaKit-package.R` | Package-level "Package options" documentation |
| `R/logger.R` | Reads the logging and error-tracking options; redacts sensitive context |
| `.env.example` | Template of observability environment variables |
| `_pkgdown.yml` | pkgdown site configuration |
| `.lintr` | Linter configuration |
| `.Rbuildignore` | Build exclusion patterns |
| `renovate.json` | Renovate dependency-update configuration |
| `.github/PULL_REQUEST_TEMPLATE.md` | PR template (issue closing keywords) |
| `renv.lock` | Dependency lock file (R 4.5.3, Bioc 3.22) |

## See also

- [Dependencies](reference--dependencies) -- full package dependency list
- [Logging and error tracking](systems--logging) -- what the runtime options control
- [Tooling](how-to-contribute--tooling) -- development tools and CI
- [Deployment](deployment) -- CI/CD and site deployment
