# modkit parser

Active contributors: carl-stone

## Purpose

`.parseModkit()` reads a single-sample modkit `pileup` bedMethyl file and
returns a tidy per-site `data.frame` in commaKit's shared parse schema. modkit
is the primary, recommended caller path. The parser's defining contract is that
modkit's observed count fields are authoritative: beta is computed as
`Nmod / Nvalid_cov`, not from the derived `fraction_modified` percentage.

## Directory layout

- `R/parse_modkit.R` - `.parseModkit()`, the `.MODKIT_CODE_MAP` and
  `.MODKIT_COLS` constants, and `.emptyParseResult()` (the shared zero-row
  schema used by all three parsers).

## Key abstractions

| Abstraction | Where | Role |
|---|---|---|
| `.parseModkit()` | `R/parse_modkit.R` | Reads one bedMethyl file, maps codes, extracts motif, computes count-based beta, returns the shared schema. |
| `.MODKIT_CODE_MAP` | `R/parse_modkit.R` | Maps modkit `mod_code` letters to mod types: `a` -> `6mA`, `m` -> `5mC`, `21839` -> `4mC`. |
| `.MODKIT_COLS` | `R/parse_modkit.R` | The 18 bedMethyl column names. |
| `.emptyParseResult()` | `R/parse_modkit.R` | Zero-row `data.frame` with the canonical parse columns, returned when nothing survives filtering. |

## bedMethyl columns

modkit `pileup` output is a strictly tab-separated bedMethyl file with 18
columns (`.MODKIT_COLS`):

`chrom, start, end, mod_code, score, strand, thickStart, thickEnd, itemRgb,
Nvalid_cov, fraction_modified, Nmod, Ncanonical, Nother_mod, Ndelete, Nfail,
Ndiff, Nnocall`

Columns 7-9 (`thickStart`, `thickEnd`, `itemRgb`) are BED compatibility fields.
Column 11 `fraction_modified` is a derived percentage on a 0-100 scale and is
deliberately not used to compute beta.

Example row from `inst/extdata/example_modkit.bed`:

```
chr_sim  99  100  a,GATC,1  30  +  99  100  255,0,0  30  93.33  28  2  0  0  0  0  0
```

Here `Nvalid_cov = 30`, `Nmod = 28`, so `beta = 28 / 30 = 0.933`, which differs
from the reported `fraction_modified = 93.33`.

## How it works

1. Read with `read.table(..., sep = "\t", quote = "", comment.char = "#",
   fill = TRUE)`. The tab delimiter is mandatory: with `sep = ""` consecutive
   whitespace would collapse and a blank required field would shift later
   bedMethyl values into the wrong columns.
2. Enforce the format: fewer than 18 columns is an error naming the tab-separated
   modkit `pileup` expectation. Only the first 18 columns are kept and named.
3. Check required fields (`chrom`, `start`, `end`, `mod_code`, `strand`,
   `Nvalid_cov`, `Nmod`, `Ncanonical`, `Nother_mod`). Any missing/blank required
   value in a row stops parsing with the offending row and field.
4. Decode `mod_code`: it is a compound `code,motif,position` string (for example
   `a,GATC,1`). Part 1 is the code, part 2 is the motif. Older modkit files with
   just a bare code produce `motif = NA`. Codes are mapped via
   `.MODKIT_CODE_MAP`; unknown codes trigger a warning and those rows are
   dropped.
5. Coerce `Nvalid_cov` to integer and drop rows below `min_coverage`. Because the
   constructor calls the parser with `min_coverage = 1L`, this drops only
   zero-coverage rows during parsing; the user-facing `min_coverage` is applied
   later at merge time.
6. Optionally filter to requested `mod_type` values.
7. Build the result. `position = start + 1L` converts 0-based BED to 1-based.
   Beta is `Nmod / Nvalid_cov` for positive-coverage rows and `0` when
   `Nvalid_cov == 0`.

## Authoritative counts and count-based beta

The parser preserves modkit's observed classes directly:

| Output column | Source field | Meaning |
|---|---|---|
| `coverage` | `Nvalid_cov` | Total valid read depth (the denominator). |
| `mod_counts` | `Nmod` | Reads called as this modification. |
| `canonical_counts` | `Ncanonical` | Reads called canonical/unmodified. |
| `other_mod_counts` | `Nother_mod` | Reads called as a non-target modification. |

`mod_counts + canonical_counts + other_mod_counts` equals `Nvalid_cov`, and
`beta = Nmod / Nvalid_cov`. Downstream count-aware analyses rely on these fields
being the raw observed counts, which is why the constructor records modkit's
count provenance as `observed_modkit_pileup`.

## Integration points

- Selected when `commaData(..., caller = "modkit")` (the default).
- Produces the `motif` per-site column consumed by `mod_context`
  (`paste(mod_type, motif, sep = "_")`) and by `expected_mod_contexts`
  filtering in [Data import](features--data-import).
- Its count fields populate the `mod_counts`, `canonical_counts`, and
  `other_mod_counts` assays of the [`commaData`](primitives--commadata)
  object; see [field reference](reference--data-models).

## Entry points for modification

- Add a modification code by extending `.MODKIT_CODE_MAP`.
- Change the accepted column layout by editing `.MODKIT_COLS` and the
  `ncol(raw) < 18L` guard.
- Adjust required-field validation in the `required_fields` block.

## Key source files

| File | Responsibility |
|---|---|
| `R/parse_modkit.R` | modkit bedMethyl parsing, code/motif mapping, count-based beta, shared empty result. |
| `R/commaData_constructor.R` | Calls `.parseModkit()` and merges the result. |
