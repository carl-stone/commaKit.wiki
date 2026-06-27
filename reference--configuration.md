# Configuration

Active contributors: Carl Stone

## Purpose

This page lists the configurable inputs of commaKit: the arguments accepted by the `commaData()` constructor, and the package options and environment variables that control error tracking and structured logging. Constructor details are drawn from the roxygen in `R/commaData_constructor.R`; the option names come from `R/commaKit-package.R` and `R/logger.R`.

## Constructor arguments

`commaData()` (`R/commaData_constructor.R`) parses one or more methylation calling output files and assembles them into a sites x samples `commaData` object.

| Argument | Type | Default | Description |
|---|---|---|---|
| `files` | named character vector | required | Maps sample names to file paths, for example `c(ctrl_1 = "/path/ctrl_1.bed")`. Names must match `colData$sample_name`. |
| `colData` | `data.frame` | required | One row per sample. Must contain `sample_name` and `replicate`. An optional `condition` column is used by design-aware functions such as `diffMethyl()`. Extra columns are preserved. |
| `genome` | named integer vector, FASTA path, `DNAStringSet`, or `BSgenome`, or `NULL` | `NULL` | Genome size information. Multi-sequence sources are restricted to chromosomes present in the data. Chromosomes are treated as circular by default when genome info is attached. |
| `annotation` | GFF3/BED path, `GRanges`, or `NULL` | `NULL` | Genomic annotation. If `NULL`, the annotation slot stays empty. |
| `mod_type` | character vector or `NULL` | `NULL` | Modification types to retain (for example `"6mA"` or `c("6mA", "5mC")`). `NULL` keeps all detected types. |
| `motif` | character string or `NULL` | `NULL` | A DNA motif (for example `"GATC"`) to locate genome-wide with `findMotifSites()`, stored in `motifSites`. Requires `genome` to be a FASTA, `DNAStringSet`, or `BSgenome` (not an integer vector). Distinct from per-site `rowData(object)$motif`. |
| `expected_mod_contexts` | named list or `NULL` | `NULL` | Maps mod_type strings to motif vectors, for example `list("6mA" = "GATC", "5mC" = c("CCWGG", "CCGG"))`. Sites whose `mod_context` does not match are dropped. Use `NA` in the motif vector to retain NA-motif (Dorado/Megalodon) sites. |
| `min_coverage` | integer | `5L` | Minimum read depth. Sites with coverage below this in a sample have their beta value set to `NA`; coverage is preserved. |
| `caller` | character string | `"modkit"` | The methylation caller that produced the input files. One of `"modkit"`, `"megalodon"`, or `"dorado"`. |

## Package options and environment variables

commaKit records structured breadcrumbs and can capture or forward error events when contextual error tracking is enabled. All tracking is off by default. The logger redacts sensitive fields (for example anything matching `password`, `secret`, `token`, `dsn`, `email`) before emitting events, so DSNs and credentials passed through context are masked. See `R/commaKit-package.R` and `R/logger.R`.

| Option (and env var) | Type | Default | Effect |
|---|---|---|---|
| `commaKit.error_tracking` (`COMMAKIT_ERROR_TRACKING`) | logical / string | off | Master switch. Enable with `TRUE`, `"1"`, `"true"`, `"yes"`, `"sentry"`, or `"structured"` to capture error events. |
| `commaKit.error_tracking.events` | list | unset | Read-only sink. Captured error events are stored here when tracking is enabled. |
| `commaKit.error_tracking.reporter` | function | unset | In-process callback `function(event)` that receives each error event payload. |
| `commaKit.sentry.dsn` (`SENTRY_DSN`, `COMMAKIT_SENTRY_DSN`) | string | unset | Sentry DSN. When set and the suggested `curl` package is installed, captured errors are sent to Sentry. A non-empty DSN also implicitly enables tracking. |
| `commaKit.error_tracking.user` | list | env-derived | Optional user context attached to events; falls back to `COMMAKIT_USER_*` environment variables. |
| `commaKit.error_tracking.release` | string | package version | Release identifier for events; falls back to `SENTRY_RELEASE`, then `commaKit@<version>`. |
| `commaKit.error_tracking.environment` | string | `"production"` | Environment label; falls back to `COMMAKIT_ENVIRONMENT`, then `SENTRY_ENVIRONMENT`. |
| `commaKit.error_tracking.timeout` | numeric (seconds) | `2` | Request timeout for sending events; falls back to `COMMAKIT_ERROR_TRACKING_TIMEOUT`. |
| `commaKit.error_tracking.connect_timeout` | numeric (seconds) | `1` | Connection timeout for sending events; falls back to `COMMAKIT_ERROR_TRACKING_CONNECT_TIMEOUT`. |

Structured logging to the console is a separate switch: set `commaKit.log` (or `COMMAKIT_LOG`) to a truthy value such as `"1"`, `"true"`, `"json"`, or `"structured"` to emit JSON log lines for parse and construction events.

## Related pages

- [Data models](reference--data-models)
- [Dependencies](reference--dependencies)
- [commaData](primitives--commadata)
