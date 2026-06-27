# Site annotation

Active contributors: Carl Stone

## Purpose

Site annotation assigns genomic-feature context to the per-site rows of a
[commaData](primitives--commadata) object. Each methylation site is a 1-bp
range in `rowRanges()` (see [Sites and mod_context](primitives--sites-and-mod-context)),
and annotation answers questions such as "which gene, CDS, or binding site is
this site in or near, and where within that feature does it fall". The feature
side of the analysis is built from a loaded annotation (GFF3 or BED) or from
motif positions computed directly from a genome sequence.

Three functions cover the workflow:

- `findMotifSites()` locates all instances of a sequence motif (the bacterial
  analogue of CpG-island finding, e.g. all GATC Dam sites) and returns them as a
  `GRanges`.
- `loadAnnotation()` reads a GFF3 or BED file into a `GRanges` with standardized
  `feature_type` and `name` metadata columns.
- `annotateSites()` aligns sites to those features with
  `GenomicRanges::findOverlaps()` and writes parallel list-columns into
  `rowData`.

## Key functions

| Function | File | Description |
|---|---|---|
| `annotateSites()` | `R/annotateSites.R` | Annotate sites against a feature `GRanges`, adding parallel list-columns (`feature_types`, `feature_names`, `rel_position`, `frac_position`) to `rowData`. |
| `loadAnnotation()` | `R/load_annotation.R` | Read a GFF3 or BED file into a `GRanges` with standardized `feature_type` and `name` columns. |
| `findMotifSites()` | `R/find_motif_sites.R` | Find all forward- and reverse-strand instances of a DNA motif in a genome and return them as a sorted `GRanges`. |

## How it works

### Loading features

`loadAnnotation()` (`R/load_annotation.R`) detects the file format from its
extension (`.gff`, `.gff3`, or `.bed`, optionally compressed with `.gz`,
`.bz2`, or `.xz`), imports it with `rtracklayer::import()`, then standardizes
the metadata columns so downstream code can rely on two columns always being
present:

- `feature_type`: for GFF3 this is the type column (column 3, e.g. `gene`,
  `CDS`, `rRNA`); for BED it is set to the literal `"region"`.
- `name`: for GFF3 it prefers the `Name` attribute and falls back to `ID`; for
  BED it uses the `name` column when present, otherwise `NA`.

For GFF3 input that already carries a `feature_type` attribute (column 9, used
by EcoCyc-style annotations to record sigma-factor identity), the original
attribute is preserved as `feature_subtype` before the type column overwrites
`feature_type`. All other source metadata columns are retained. An optional
`feature_types` argument filters the result to the requested types. The function
requires the `rtracklayer` package.

`findMotifSites()` (`R/find_motif_sites.R`) is an alternative feature source for
motif-driven analyses. Given a genome (a `DNAStringSet`, a `BSgenome` object, or
a FASTA path) and a motif string with IUPAC ambiguity codes, it matches the
motif on the forward strand and its reverse complement on the minus strand using
`Biostrings::matchPattern()`. Palindromic motifs (e.g. GATC) are emitted on both
strands at the same positions without duplication. The result is a sorted
`GRanges`, one range per instance, width `nchar(motif)`, carrying a `motif`
metadata column. It requires `Biostrings`.

### Annotating sites

`annotateSites()` (`R/annotateSites.R`) takes a `commaData` object and a feature
`GRanges` (or `NULL` to use `annotation(object)`). It validates that the feature
mcols contain `feature_col` (default `"feature_type"`) and `name_col` (default
`"name"`), then aligns sites to features with a single `findOverlaps()` call over
a per-site search window (`window` bp, default 50). Windows that cross the origin
on circular chromosomes are split so both segments are visible to
`findOverlaps()`. Alignment uses genomic overlap, never row names or `site_key`
display strings.

```mermaid
flowchart TD
  A[commaData sites: rowRanges 1-bp ranges] --> B[Expand each site by window bp]
  F[Feature GRanges: feature_type, name] --> C
  B --> C[GenomicRanges::findOverlaps]
  C --> D[Per hit: rel_position signed strand-aware]
  C --> E[Per hit: frac_position 0-1 inside feature, NA outside]
  D --> G[splitAsList into parallel list-columns]
  E --> G
  G --> H[keep filter: all / overlap / proximity / metagene]
  H --> I[rowData list-columns: feature_types, feature_names, rel_position, frac_position]
```

For each site/feature hit the function computes two quantities, both
strand-aware:

- `rel_position` (IntegerList): signed distance. `0` means the site is inside the
  feature, negative means upstream (before the feature in the direction of
  transcription), and positive means downstream. On the minus strand the sign is
  flipped so the convention is biological rather than coordinate-based. Circular
  chromosomes use modular distance to the nearest feature edge.
- `frac_position` (NumericList): fractional position within the feature body,
  clamped to `[0, 1]`. The transcription start (TSS) is 0 and the transcription
  terminus (TTS) is 1, computed from `feat_start` on the plus strand and
  `feat_end` on the minus strand. It is `NA` when the site lies outside the
  feature, and 1-bp features use a denominator floor to avoid dividing by zero.

The results are split into list-columns with `S4Vectors::splitAsList()` keyed by
site index, so each site row holds a (possibly empty) vector of associations.

### The three annotation modes

The `keep` argument selects which associations and columns are retained, which
yields three practical modes plus the default:

- `keep = "all"` (default): every association within the window, with all four
  list-columns.
- `keep = "overlap"`: subset each site to associations where `rel_position == 0`
  (the site is inside the feature). Drops `rel_position` and `frac_position`. A
  site with no inside features is intergenic and gets length-0 entries. This is
  the feature-type/feature-name per site view.
- `keep = "proximity"`: keeps all associations (nearest features within the
  window, with signed distance and relative position) and drops only
  `frac_position`.
- `keep = "metagene"`: subset to inside features (`rel_position == 0`) and retain
  `frac_position`, giving a strand-aware fractional position (0-1) within feature
  bodies suitable for metagene profiles. Drops `rel_position`.

The keep filter is applied with `S4Vectors::mendoapply()` so the typed List
subclasses (`CharacterList`, `IntegerList`, `NumericList`) are preserved while
all parallel columns are subset together.

### List-column design

All annotation columns are strictly parallel list-columns: element `j` in
`feature_types[[i]]` corresponds to element `j` in `feature_names[[i]]`,
`rel_position[[i]]`, and `frac_position[[i]]` for site `i`. This is a deliberate
design choice (see [Design decisions](background--design-decisions), D-004):
a single methylation site can sit inside or near several overlapping features,
and the package never collapses these to a single closest feature. Extra feature
metadata requested via `metadata_cols` is passed through as additional parallel
`CharacterList` columns named `{column}_values`, preserving the same per-element
alignment.

Intergenic sites (no features within `window`) receive length-0 list elements in
every column rather than `NA`, so the correct test for "no annotation" is
`lengths(col) == 0`, not `is.na()`. For example,
`which(lengths(siteInfo(annotated)$feature_names) == 0)` selects intergenic
sites, and `lengths(col) > 0` selects annotated ones.

## Integration points

- Consumes feature `GRanges` produced by `loadAnnotation()` or
  `findMotifSites()`, or the annotation stored on a
  [commaData](primitives--commadata) object via `annotation(object)`.
- Writes list-columns into `rowData`, which then travel with the object through
  `results()` and downstream steps.
- The list-columns are the input to [Enrichment analysis](features--enrichment-analysis),
  which tests whether differentially methylated sites concentrate in particular
  feature types or positions.
- Metagene fractional positions feed positional summaries used by
  [Visualization](features--visualization).
- Annotation is orthogonal to [Differential methylation](features--differential-methylation):
  sites are annotated independently of testing, and the two sets of `rowData`
  columns coexist.

## Entry points for modification

- To change how features are read or which metadata columns are standardized,
  edit `.standardizeAnnotationMcols()` and `.annotationFileExt()` in
  `R/load_annotation.R`.
- To change the overlap/window logic, circular-chromosome handling, or the
  signed-distance and fractional-position formulas, edit
  `.annotateSites_unified()`, `.expandSiteWindows()`, and
  `.circularFeatureRelPosition()` in `R/annotateSites.R`.
- To add or change annotation modes (the `keep` argument), edit
  `.applyKeepFilter()` in `R/annotateSites.R`; preserve the parallel-list
  invariant by subsetting every column with the same indices.
- To change motif matching (e.g. strand handling or palindrome detection), edit
  `findMotifSites()` and its `.loadGenomeSequences()` helper in
  `R/find_motif_sites.R`.

## Key source files

| File | Role |
|---|---|
| `R/annotateSites.R` | `annotateSites()` plus internal annotation, window-expansion, circular-distance, and keep-filter helpers. |
| `R/load_annotation.R` | `loadAnnotation()` and the format-detection and mcols-standardization helpers. |
| `R/find_motif_sites.R` | `findMotifSites()` and genome-sequence loading. |
