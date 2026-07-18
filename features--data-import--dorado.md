# Dorado parser

Active contributors: carl-stone

## Purpose

`.parseDorado()` reads a Dorado-aligned BAM file carrying MM (base
modification) and ML (modification likelihood) tags and aggregates per-read
modification calls into per-site beta values. It lets users import Dorado output
without a separate modkit step, although running `modkit pileup` on the BAM and
loading the result with `caller = "modkit"` remains the simpler recommended
workflow.

## Directory layout

- `R/parse_dorado.R` - `.parseDorado()` plus two helpers: `.cigarToRefPos()`
  (CIGAR-based read-to-reference mapping) and `.parseMmTag()` (MM/ML tag
  decoding).

## Key abstractions

| Abstraction | Where | Role |
|---|---|---|
| `.parseDorado()` | `R/parse_dorado.R` | Reads the BAM, walks each read, aggregates per-site counts, returns the shared parse schema. |
| `.cigarToRefPos()` | `R/parse_dorado.R` | Maps each read base to its 1-based reference position, or `NA` for inserted/soft-clipped bases. |
| `.parseMmTag()` | `R/parse_dorado.R` | Decodes MM/ML tags into per-base calls (`read_pos`, `mod_type`, `is_mod`). |
| `.MODKIT_CODE_MAP` (shared) | `R/parse_modkit.R` | Reused to map MM modification codes to mod types. |

## How it works

The BAM is read with `Rsamtools::scanBam()` using a `ScanBamParam` that
requests `rname`, `strand`, `pos`, `cigar`, `seq`, `flag`, and the `MM`/`ML`
tags. `Rsamtools` is an optional dependency and an accompanying `.bai` index
must exist.

```mermaid
flowchart TD
    A["Dorado BAM (+ .bai)"] --> B["Rsamtools::scanBam<br/>rname/strand/pos/cigar/seq/flag<br/>tags MM, ML"]
    B --> C{for each read}
    C --> D[".cigarToRefPos()<br/>read pos -> reference pos"]
    C --> E[".parseMmTag()<br/>MM/ML -> per-base calls"]
    D --> F["map call read positions<br/>to reference positions"]
    E --> F
    F --> G["per-read site records<br/>(chrom, position, strand,<br/>mod_type, is_mod)"]
    G --> H["aggregate by site key:<br/>coverage = n reads,<br/>n_mod = sum(is_mod)"]
    H --> I["beta = n_mod / coverage;<br/>apply min_coverage + mod_type filter"]
    I --> J["shared schema, motif = NA,<br/>other_mod_counts = NA"]
```

Per-read processing:

- CIGAR decoding (`.cigarToRefPos()`): `M`/`=`/`X` advance both read and
  reference; `I` (insertion) advances the read only, leaving those bases with
  `NA` reference positions; `D`/`N` advance the reference only; `S` (soft clip)
  advances the read with `NA` reference; `H` (hard clip) and `P` (padding) are
  skipped. A malformed CIGAR returns `NULL`.
- MM/ML decoding (`.parseMmTag()`): the MM tag is split on `;` so each block is
  one modification type, enabling multiple mods in one file. Delta-position
  encoding (inter-base offsets) locates modified bases within same-type read
  bases; the parallel ML values (0-255) are scaled to 0-1 and a base is called
  modified when the probability is greater than 0.5.
- Aggregation: records are grouped by `chrom:position:strand:mod_type`. `coverage`
  is the number of reads at the site, `mod_counts` is the number called modified,
  `canonical_counts = coverage - mod_counts`, and `beta = mod_counts / coverage`.

`motif` is always `NA` because MM/ML tags do not encode sequence context;
`other_mod_counts` is always `NA` because direct BAM parsing does not decompose
non-target modified-read classes. The constructor records Dorado's count
provenance as `observed_probability_threshold`.

## Read-level skips versus call-level drops

Following ADR 0003 vocabulary, the parser distinguishes two kinds of
information loss:

- Read-level skips: an entire read contributes nothing when its MM/ML tags are
  missing, empty, or truncated, or its mapping position/CIGAR/sequence is
  unusable. No calls from that read reach any site.
- Call-level drops: individual modified-base calls whose read positions map to
  inserted or soft-clipped bases (no reference position) are discarded before
  aggregation, while the rest of the read is still used.

## Integration points

- Selected when `commaData(..., caller = "dorado")`.
- Because `motif` is `NA`, `mod_context` falls back to just `mod_type` for these
  sites; to keep them under `expected_mod_contexts`, include `NA` in the motif
  vector (for example `list("6mA" = NA)`) - see [Data import](features--data-import).
- Motif context can be added post hoc with `findMotifSites()`.
- Feeds the [`commaData`](primitives--commadata) assays; see
  [field reference](reference--data-models).

## Entry points for modification

- Change the modified-call threshold in `.parseMmTag()` (currently ML > 0.5).
- Extend recognized modification codes via the shared `.MODKIT_CODE_MAP` in
  `R/parse_modkit.R`.
- Adjust CIGAR operation handling in `.cigarToRefPos()`.

## Key source files

| File | Responsibility |
|---|---|
| `R/parse_dorado.R` | Dorado BAM parsing, CIGAR mapping, MM/ML decoding, per-site aggregation. |
| `R/parse_modkit.R` | Provides the shared `.MODKIT_CODE_MAP` and `.emptyParseResult()`. |
| `R/commaData_constructor.R` | Calls `.parseDorado()` and merges the result. |
