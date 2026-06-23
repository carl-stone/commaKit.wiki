# Patterns and conventions

## Coding style

commaKit follows R/Bioconductor conventions with project-specific rules enforced by `.lintr`:

- 2-space indentation
- 80-character line length limit
- Object names in `snake_case`, `camelCase`, or `dotted.case` (internal functions use `.` prefix)
- UTF-8 encoding only; no non-ASCII characters in R source, roxygen, or examples

## Namespace discipline

Use explicit namespace calls where masks are known. This prevents silent dispatch to the wrong method when multiple packages export the same function name:

```r
# Good
S4Vectors::DataFrame()
GenomicRanges::findOverlaps()
dplyr::rename()

# Bad (may dispatch to wrong method)
DataFrame()
findOverlaps()
rename()
```

## Functional patterns

Prefer base R and Bioconductor APIs over external dependencies:

```r
# Good
vapply(records, `[[`, character(1L), "assay")
lapply(files, parse_function)

# Avoid (superseded)
map_dfr()
map_dbl()
```

No tidyverse dependencies. Use base R, Bioconductor APIs, or explicit narrow dependencies only.

## S4 class conventions

The `commaData` class extends `RangedSummarizedExperiment`. When modifying the class, accessor, or constructor:

1. Update `setValidity()` in `R/commaData_class.R`
2. Update accessors in `R/accessors.R`
3. Update the constructor in `R/commaData_constructor.R`
4. Update tests in `tests/testthat/test-commaData.R` and `tests/testthat/test-accessors.R`
5. Run `devtools::document()` to regenerate Rd files

Never hand-edit `man/*.Rd` files. Always regenerate from roxygen with `Rscript -e "devtools::document()"`.

## Genomic alignment

All alignment between sites uses `GenomicRanges::findOverlaps()` with explicit `mod_type`/`motif` checks. Never align by row names or string keys:

```r
# Good
hits <- findOverlaps(query_gr, subject_gr)
# Then verify mod_type and motif match

# Bad
match(paste(chrom, pos, strand, mod_type, sep = ":"), site_keys)
```

`site_key` is a computed display label, not an alignment key.

## mod_context grouping

Differential methylation and other analyses loop by `mod_context` (mod_type x motif), not just `mod_type`. This prevents spurious pooling of biologically distinct methylation events:

```r
# Good: test 6mA_GATC and 5mC_CCWGG separately
diffMethyl(obj, formula = ~condition)

# Bad: pool all 6mA sites regardless of motif
# (the package does not do this)
```

## Coverage accessor

Use `siteCoverage(object)` in new code and documentation. `coverage(commaData)` is a deprecated compatibility wrapper because `IRanges::coverage()` has a different Bioconductor meaning.

## Roxygen expectations

Every exported function needs `@param`, `@return`, `@examples`, and `@export` where appropriate. Examples that require user files, external annotation databases, internet, or heavy data belong in `\dontrun{}` (not `\donttest{}`, because CI runs donttest examples).

Keep examples small and based on bundled example data where possible.

## Assay layer policy

Raw evidence assays are immutable by convention. Derived transformations should be stored as explicitly named derived assay layers with provenance, using `.addAssayLayer()` internally. Never replace raw assays with transformed versions.

## Result layer policy

Each `diffMethyl()` run can be stored as a named result layer. Use `.addDiffMethylResultLayer()` internally. The active/default result is mirrored into bare `dm_*` columns in `rowData` for backward compatibility. Repeated unnamed calls replace the default `"diffMethyl"` layer; explicitly named runs must use unique names unless `overwrite = TRUE`.

## File naming

- R source: `function_name.R` (snake_case)
- Test files: `test-functionName.R` (mirror the source function name)
- Plot functions: `plot_noun()` (snake_case, e.g., `plot_volcano`, `plot_pca`)
- Analysis functions: `verbNoun()` (camelCase, e.g., `annotateSites`, `diffMethyl`)
- Arguments: `snake_case` (e.g., `mod_type`, `min_coverage`)
- Internal functions: `.` prefix (e.g., `.parseBetaValues`)

## What not to add

- `tidyverse` or `dplyr` as a dependency
- Hardcoded organism values (use `Seqinfo`/`seqlengths`)
- `mod_type == "6mA"` special cases in core logic
- Non-ASCII characters in R source
- `diag()` with scalar arguments (creates an identity matrix, not a 1x1 matrix)

## See also

- [Testing](how-to-contribute--testing) -- test framework and conventions
- [Development workflow](how-to-contribute--development-workflow) -- branch, code, test, PR cycle
- [Design decisions](background--design-decisions) -- rationale for these conventions
