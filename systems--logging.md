# Logging and error tracking

Active contributors: Carl

commaKit has an opt-in observability layer that emits structured JSON log events and captures Sentry-style error reports with breadcrumbs. Both are off by default, add no dependencies to normal runs, and degrade safely when nothing is configured. The whole subsystem lives in one file, `R/logger.R`, and is wired into the `commaData()` constructor's parse-then-merge path.

## Purpose

The logging layer answers two operational questions without changing the package's normal, quiet behavior:

- **What is the pipeline doing right now?** Structured log events (`commaData_construct_started`, `sample_parse_started`, `sample_parse_finished`, `expected_mod_contexts_sites_dropped`, `commaData_construct_finished`) record construction progress as machine-readable JSON.
- **Why did a run fail, and in what context?** Error tracking captures the failing condition, a sanitized context payload, a breadcrumb trail of recent events, and an R stack trace, then optionally ships it to Sentry.

Everything is gated behind options and environment variables, so a default `library(commaKit)` session emits nothing and pulls in no extra packages.

## Directory layout

| File | Role |
|---|---|
| `R/logger.R` | All internal logging and error-tracking helpers (prefixed `.comma_`) |
| `R/commaData_constructor.R` | Only production caller: emits log events and wraps per-sample parsing in `withCallingHandlers()` |
| `R/commaKit-package.R` | Documents the package options in the "Package options" roxygen section |
| `tests/testthat/test-logger.R` | Contract tests for JSON serialization, gating, breadcrumbs, error events, and Sentry envelope formatting |

## Key abstractions

| Function | File | Purpose |
|---|---|---|
| `.comma_log_event()` | `R/logger.R` | Build a structured event, add a breadcrumb, and write JSON to the log connection when logging is enabled |
| `.comma_log_enabled()` | `R/logger.R` | Gate logging on `options(commaKit.log=...)` or `COMMAKIT_LOG` |
| `.comma_track_error()` | `R/logger.R` | Log an `error_captured` event and, when error tracking is on, build and send a full error event |
| `.comma_error_tracking_enabled()` | `R/logger.R` | Gate error tracking on options, env vars, or a configured Sentry DSN |
| `.comma_add_breadcrumb()` | `R/logger.R` | Append a sanitized breadcrumb to a bounded ring buffer in `options()` |
| `.comma_error_event()` | `R/logger.R` | Assemble a Sentry-shaped event payload (tags, contexts, breadcrumbs, exception, stacktrace) |
| `.comma_send_error_event()` | `R/logger.R` | Store the event, call an in-process reporter, or POST a Sentry envelope via `curl` |
| `.comma_sanitize_context()` | `R/logger.R` | Coerce arbitrary context to JSON-safe values, drop empty/NA, redact sensitive names, and truncate long vectors |
| `.comma_redact_fields()` | `R/logger.R` | Recursively replace values whose names match sensitive patterns with `[REDACTED]` before they enter a breadcrumb or event |
| `.comma_sensitive_field()` | `R/logger.R` | Test a field name against the sensitive-name pattern (password, token, secret, email, DSN, etc.) |
| `.comma_empty_value()` | `R/logger.R` | Detect NULL, zero-length, all-NA, and empty-string values so they drop out of sanitized context |
| `.comma_json_object()` / `.comma_json_value()` / `.comma_json_string()` | `R/logger.R` | A dependency-free JSON serializer with RFC-compliant string escaping |
| `.comma_sentry_envelope_url()` | `R/logger.R` | Parse a DSN into the `/api/<project>/envelope/` endpoint |
| `.comma_stack_frames()` | `R/logger.R` | Convert `sys.calls()` into Sentry stack frames with `srcref` file/line data |
| `.comma_event_id()` | `R/logger.R` | Generate a deterministic 32-hex event id without an external hashing dependency |

## How it works

Structured logging and error tracking share the same entry points but are gated independently. A single `.comma_log_event()` call always records a breadcrumb (when error tracking is on) and only prints JSON (when logging is on).

```mermaid
graph TD
    C[commaData constructor] -->|progress events| LE[.comma_log_event]
    C -->|withCallingHandlers error| TE[.comma_track_error]
    LE -->|always| BC[.comma_add_breadcrumb ring buffer]
    LE -->|if logging enabled| JSON[JSON line to log connection]
    TE --> LE
    TE -->|if tracking enabled| EV[.comma_error_event]
    EV --> SEND[.comma_send_error_event]
    SEND --> STORE[store in options buffer]
    SEND -->|reporter set| RPT[in-process reporter]
    SEND -->|DSN + curl| SENTRY[POST Sentry envelope]
```

### Structured logging

`.comma_log_event()` builds a named list with `timestamp` (UTC, millisecond precision), `level`, `event`, `package`, an optional `component`, and any extra fields passed through `...`. NULL fields are dropped. It always calls `.comma_add_breadcrumb()`, then returns early unless `.comma_log_enabled()` is true. When enabled, it serializes the event with `.comma_json_object()` and writes one JSON line to the connection from `options(commaKit.log.connection)` (default `stdout()`). Writes are wrapped in `tryCatch()` so a broken connection never aborts an analysis.

Logging turns on when `options(commaKit.log)` or `COMMAKIT_LOG` is set to one of `1`, `true`, `yes`, `json`, or `structured`.

### Error tracking and breadcrumbs

Breadcrumbs accumulate in `options(commaKit.error_tracking.breadcrumbs)` as a bounded ring buffer (default 50, configurable via `commaKit.error_tracking.max_breadcrumbs`). Each breadcrumb carries a timestamp, category, level, message, and sanitized data. They are only recorded when error tracking is enabled, so a normal session keeps no state.

When a tracked operation fails, `.comma_track_error()` first logs an `error_captured` event, then (if tracking is on) builds a Sentry-shaped event via `.comma_error_event()`. The event includes tags (`package`, `component`, `operation`), runtime/trace contexts, user context, the breadcrumb trail, and an exception entry with a stack trace derived from `sys.calls()` and `srcref` attributes.

`.comma_send_error_event()` resolves three delivery paths in order:

1. Always store the event in a bounded `options(commaKit.error_tracking.events)` buffer (default 25).
2. If `options(commaKit.error_tracking.reporter)` is a function, call it with the event payload (useful for tests and custom sinks).
3. If a Sentry DSN is configured and the suggested `curl` package is installed, POST a Sentry envelope to the parsed endpoint with short connect/read timeouts.

Error tracking turns on when `options(commaKit.error_tracking)` / `COMMAKIT_ERROR_TRACKING` is set to a truthy value, or whenever a DSN is present via `commaKit.sentry.dsn`, `COMMAKIT_SENTRY_DSN`, or `SENTRY_DSN`.

### Sensitive-field redaction

Both delivery paths scrub secrets before anything is buffered, logged, or shipped. `.comma_log_event()` runs every extra field through `.comma_redact_fields()` before the breadcrumb and JSON write, and `.comma_sanitize_context()` applies the same rule when assembling error-event context. Redaction walks nested lists and named atomic vectors, so a secret tucked inside a sub-list or a named element is still caught.

A field is sensitive when its name matches `.comma_sensitive_field()`, a case-insensitive pattern covering `password`, `passwd`, `secret`, `token`, `api_key`/`api-key`, `access_key`, `private_key`, `dsn`, `authorization`, `cookie`, and `email`. Matching values are replaced with the literal string `[REDACTED]` rather than dropped, so reviewers can see that a field existed without seeing its value. This keeps user identifiers like `COMMAKIT_USER_EMAIL` out of breadcrumbs and Sentry events even when callers pass them as context.

`.comma_empty_value()` complements redaction by removing NULL, zero-length, all-NA, and empty-string fields entirely, so sanitized context stays compact.

### Dependency-free JSON

`R/logger.R` ships its own JSON serializer rather than depending on `jsonlite`. `.comma_json_object()` requires named fields, `.comma_json_value()` handles logicals, finite numerics (non-finite becomes `null`), dates/times in UTC ISO-8601, factors, named lists (objects), and unnamed vectors/lists (arrays). `.comma_json_string()` escapes control characters and quotes per the JSON spec. This keeps the observability layer free of new hard dependencies; only the optional Sentry HTTP path needs `curl`.

## Integration points

- **commaData constructor**: `R/commaData_constructor.R` emits construction and per-sample parse events and wraps `parser_fn()` in `withCallingHandlers(error = ...)` so a parse failure is reported through `.comma_track_error()` with the caller, sample name, file, and `min_coverage` as context. See [commaData container](systems--comma-data).
- **Load order**: `logger.R` is listed second in the `DESCRIPTION` `Collate` field (right after `commaKit-package.R`), so its helpers are defined before any consumer.
- **Optional Sentry transport**: the only external dependency is the suggested `curl` package, used solely to POST envelopes. See [dependencies](reference--dependencies).
- **Runtime configuration**: all options and environment variables are catalogued in [configuration](reference--configuration).

## Entry points for modification

- **Instrument a new code path**: call `.comma_log_event("<event>", component = "<area>", ...)` at the points you want visible, mirroring the constructor's start/finish pairs. Wrap risky calls in `withCallingHandlers()` and route failures through `.comma_track_error()`.
- **Add a custom error sink**: set `options(commaKit.error_tracking.reporter = function(event) ...)` instead of a DSN; the reporter receives the full event list.
- **Extend the event payload**: edit `.comma_error_event()` for new tags/contexts, keeping values JSON-serializable so `.comma_sanitize_context()` and `.comma_json_value()` handle them.

## Key source files

| File | Purpose |
|---|---|
| `R/logger.R` | Structured logging, breadcrumbs, error events, JSON serializer, Sentry transport |
| `R/commaData_constructor.R` | Instrumented construction path and error handler |
| `R/commaKit-package.R` | Package-options documentation |
| `tests/testthat/test-logger.R` | Logger contract tests |

## See also

- [commaData container](systems--comma-data) -- the instrumented construction path
- [Configuration](reference--configuration) -- logging and error-tracking options
- [Dependencies](reference--dependencies) -- optional `curl` for Sentry transport
- [Debugging](how-to-contribute--debugging) -- troubleshooting runbook
