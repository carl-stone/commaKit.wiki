# Megalodon parser

Active contributors: carl-stone

## Purpose

`.parseMegalodon()` reads a legacy Megalodon per-read modification BED file and
aggregates per-read probabilities into per-site beta and coverage. It exists for
backward compatibility with older Megalodon output; new work should prefer the
modkit or Dorado paths.

## Directory layout

- `R/parse_megalodon.R` - `.parseMegalodon()` and the numeric-field validator
  `.parseMegalodonNumericField()`.

## Key abstractions

| Abstraction | Where | Role |
|---|---|---|
| `.parseMegalodon()` | `R/parse_megalodon.R` | Reads a per-read BED, aggregates to per-site beta/coverage, returns the shared parse schema. |
| `.parseMegalodonNumericField()` | `R/parse_megalodon.R` | Validates and coerces numeric fields (start/end/mod_prob), erroring on missing, non-finite, or out-of-range values. |
| `.checkModTypeValues()` | `R/accessors.R` | Validates that the explicit `mod_type` is one of `6mA`, `5mC`, `4mC`. |

## How it works

Megalodon per-read output is a tab-separated BED with at least 7 columns:

```
chrom  start  end  read_id  score  strand  ...  mod_prob
```

Column 1 is `chrom`, 2 is `start`, 3 is `end`, 6 is `strand`, and the last
column is the per-read modification probability `mod_prob`.

1. `mod_type` must be supplied explicitly and must be a single valid modification
   type. Megalodon files are modification-type-specific and do not encode the
   type, so the parser cannot auto-detect it and stops if it is missing.
2. Read with `read.table(..., sep = "\t", comment.char = "#", fill = TRUE)`.
   Fewer than 7 columns is an error.
3. `start`, `end`, and `mod_prob` are validated by
   `.parseMegalodonNumericField()` (integers for coordinates, `mod_prob` bounded
   to 0-1); missing or malformed values stop parsing with the offending row.
4. Convert `position = start + 1L` (0-based to 1-based).
5. Aggregate per read to per site with `stats::aggregate()` grouped by
   `chrom + position + strand + mod_type`:
   - `beta` = mean of per-read `mod_prob` at the site
   - `coverage` = number of reads at the site
6. Apply the `min_coverage` filter, dropping sites below the threshold.

Because this parser aggregates probabilities rather than observed base calls,
`motif` is always `NA` and the count assays `mod_counts`, `canonical_counts`,
and `other_mod_counts` are all `NA`. The constructor records Megalodon's count
provenance as `unavailable_probability_input` and marks those assay layers as
`unavailable`.

## Integration points

- Selected when `commaData(..., caller = "megalodon")`.
- As with Dorado, `motif` is `NA`, so `mod_context` falls back to `mod_type`;
  keep such sites under `expected_mod_contexts` by including `NA` in the motif
  vector - see [Data import](features--data-import).
- Contributes only `methylation` (beta) and `coverage` assays with real values;
  the count assays are `NA`. See [`commaData`](primitives--commadata) and
  [field reference](reference--data-models).

## Entry points for modification

- Change the per-site aggregation statistic in the `stats::aggregate()` call.
- Adjust field validation rules in `.parseMegalodonNumericField()`.

## Key source files

| File | Responsibility |
|---|---|
| `R/parse_megalodon.R` | Legacy Megalodon per-read parsing and numeric-field validation. |
| `R/commaData_constructor.R` | Calls `.parseMegalodon()` and merges the result. |
