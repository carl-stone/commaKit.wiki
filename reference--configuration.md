# Configuration

commaKit is configured through R options and environment variables, all of them optional and off by default. The only configurable subsystem is structured logging and error tracking (`R/logger.R`). The package has no config file; defaults are chosen so normal use needs no setup.

## Logging

Structured JSON breadcrumbs are emitted when logging is enabled. Logging is off by default and never interferes with normal use.

| Option | Env var | Default | Meaning |
|---|---|---|---|
| `commaKit.log` | `COMMAKIT_LOG` | `FALSE` | Enable JSON logging of parse/construct events. Truthy values: `1`, `true`, `yes`, `json`, `structured` |
| `commaKit.log.connection` | - | `stdout()` | Where log lines are written |

Enable during a debugging session:

```r
options(commaKit.log = TRUE)
# or, from the shell: COMMAKIT_LOG=true
```

Log fields are redacted before emission via `.comma_redact_fields()`.

## Error tracking

commaKit can capture recent error events in-process and optionally forward them to Sentry. Error tracking is off by default.

| Option | Env var | Default | Meaning |
|---|---|---|---|
| `commaKit.error_tracking` | `COMMAKIT_ERROR_TRACKING` | `FALSE` | Enable in-process error capture |
| `commaKit.error_tracking.events` | - | `list()` | Captured event list (read with `getOption(...)`) |
| `commaKit.error_tracking.max_events` | - | `25L` | Max events retained |
| `commaKit.error_tracking.reporter` | - | `NULL` | `function(event)` callback for in-process reporting |
| `commaKit.error_tracking.breadcrumbs` | - | `list()` | Recent breadcrumb ring buffer |
| `commaKit.error_tracking.max_breadcrumbs` | - | `50L` | Max breadcrumbs retained |
| `commaKit.error_tracking.event_counter` | - | `0L` | Internal event counter |

Inspect captured events:

```r
options(commaKit.error_tracking = TRUE)
# ... run code that errors ...
getOption("commaKit.error_tracking.events")
```

### Sentry forwarding

When a Sentry DSN is set and the suggested `curl` package is installed, captured errors are forwarded to Sentry.

| Option | Env var | Default | Meaning |
|---|---|---|---|
| `commaKit.sentry.dsn` | `SENTRY_DSN` (also `COMMAKIT_SENTRY_DSN`) | `""` | Sentry project DSN |
| `commaKit.error_tracking.timeout` | `COMMAKIT_ERROR_TRACKING_TIMEOUT` | `"2"` | Request timeout (seconds) |
| `commaKit.error_tracking.connect_timeout` | `COMMAKIT_ERROR_TRACKING_CONNECT_TIMEOUT` | `"1"` | Connect timeout (seconds) |
| `commaKit.error_tracking.user` | `COMMAKIT_USER_ID` / `COMMAKIT_USER_EMAIL` / `COMMAKIT_USER_NAME` | `NULL` | Optional user context |
| `commaKit.error_tracking.environment` | `COMMAKIT_ENVIRONMENT` | unset | Deployment environment tag |
| `commaKit.error_tracking.release` | - | unset | Release/version tag |

## Other package options

`R/commaKit-package.R` documents the package-level help page (`?commaKit`) and suppresses two R CMD check notes via `utils::globalVariables(c(".data", "color"))` for ggplot2 `.data` pronoun use and the `color` computed aesthetic in `plot_tss_profile()`. These are not user-configurable options.

## Related

- [Debugging](how-to-contribute--debugging) - how to use logging and error tracking while troubleshooting.
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) - error tracking conventions.
- `R/logger.R` - the implementation.
