# Patterns and conventions

commaKit follows Bioconductor idioms and a small set of project-specific rules recorded in `dev/knowledge/design-decisions.md`. This page summarizes the conventions a contributor needs before touching `R/`. The full decision records are in [Design decisions](background--design-decisions).

## Naming

Recorded as D-010:

- Analysis functions use `verbNoun()` camelCase: `annotateSites`, `diffMethyl`, `summarizeRegions`, `filterSites`.
- Plot functions use `plot_noun()` snake_case: `plot_volcano`, `plot_pca`, `plot_genome_track`.
- Arguments use snake_case: `mod_type`, `min_coverage`, `mod_context`.
- Internal (unexported) functions use a `.` prefix: `.parseModkit`, `.addAssayLayer`, `.checkModTypeValues`.

The `.lintr` config accepts `snake_case`, `camelCase`, `dotted.case`, and `symbols`, plus the internal `^\.[A-Za-z]...` pattern.

## Data model rules

- **Genomic coordinates stay in `rowRanges()`.** Do not move positions back into ordinary row-data columns. Rows must be 1-bp `GRanges`; the class validity check rejects width != 1 ranges.
- **`mod_context` is derived, not stored** (D-011). Compute it from `mod_type` and `motif` via `modContexts()`; do not add a persistent column.
- **`mod_type` is a factor** with levels `c("4mC", "5mC", "6mA")`, enforced by S4 validity.
- **Use `siteCoverage(object)`** for the coverage assay. `coverage(commaData)` is deprecated compatibility because `IRanges::coverage()` has a different Bioconductor meaning.
- **Alignment uses `findOverlaps()`** plus explicit `mod_type`/`motif` checks (D-012). Never align assays by row names or `site_key` strings.

## Analysis rules

- **Modification-type agnostic** (D-008): never special-case a single mod_type. `modTypes(object)` returns what is present.
- **Genome size from `Seqinfo`** (D-009): read chromosome lengths from `seqlengths(object)`, never hardcode.
- **Differential methylation loops by `mod_context`** (D-001), reports effect sizes on the beta scale (D-002), and corrects p-values genome-wide across all tested contexts (D-003).
- **`dm_padj` is commaKit's adjusted p-value** (D-015); backend q-values live only in backend-specific columns like `dm_methylkit_qvalue`.
- **`annotateSites()` keeps list-columns** (D-004); do not collapse to a single closest feature.

## Layered evidence

- Raw assays (`methylation`, `coverage`, `mod_counts`, `canonical_counts`) are immutable. Derived layers are added with `.addAssayLayer()` under unique names with provenance (D-013). See [Assay layers](primitives--assay-layers).
- Differential methylation runs are named result layers; the active run mirrors into bare `dm_*` columns (D-014). See [Result layers](primitives--result-layers).

## Coding style

- Tidyverse style guide with 2-space indentation and an 80-character line width, enforced by `styler::style_pkg()` and `lintr` in CI.
- Prefer base R, Bioconductor APIs, or narrow explicit dependencies. Do not add tidyverse.
- Use explicit namespaces where masks are known: `dplyr::rename()`, `S4Vectors::DataFrame()`, and similar. `S4Vectors::rename()` masking is a documented gotcha (P-002).
- Prefer base `vapply()`/`lapply()` and `purrr::list_rbind()` over superseded `map_dfr()`/`map_dbl()`.
- Avoid non-ASCII characters in R source, roxygen, and examples (they cause R CMD check notes, G-004).

## Documentation

- Every exported function needs `@param`, `@return`, `@examples`, and `@export`.
- Examples that need user files, external databases, internet, or heavy data belong in `\dontrun{}`, not `\donttest{}`, because CI runs donttest examples (G-006).
- `man/*.Rd` is generated. Do not hand-edit it; run `Rscript -e "devtools::document()"` after roxygen changes.

## Error tracking

commaKit records structured breadcrumbs for parsing and construction events through `R/logger.R`. Enable with `options(commaKit.error_tracking = TRUE)` or `COMMAKIT_ERROR_TRACKING=true`; optionally forward to Sentry via `options(commaKit.sentry.dsn = "...")` when the suggested `curl` package is installed. See [Configuration](reference--configuration).
