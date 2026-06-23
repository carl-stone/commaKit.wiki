# Site annotation

commaKit annotates methylation sites relative to genomic features with `annotateSites()`, which uses `GenomicRanges::findOverlaps()` to locate every feature within a search window of each site and stores all associations as parallel list columns in `rowData`. The design preserves all feature associations per site rather than collapsing to a single nearest feature, so overlap, proximity, and metagene analyses can all be served from one annotation pass.

## Purpose

The annotation system maps each 1-bp methylation site in a `commaData` object to nearby genomic features (genes, CDS, binding sites, and so on) and records the relationship as typed, strand-aware relative positions. It is deliberately lossless: a site near three genes keeps all three associations, and downstream functions (metagene plots, enrichment, regional summaries) can choose how to use them.

Three supporting functions feed the annotation system. `loadAnnotation()` reads GFF3 or BED files into a standardized `GRanges`. `findMotifSites()` scans a genome for all instances of a sequence motif (the bacterial analogue of CpG island finding). The constructor wires both into the `commaData` object via metadata slots.

## Key abstractions

| Abstraction | Description |
|-------------|-------------|
| `annotateSites()` | Exported function that adds annotation list columns to `rowData(object)`. The single entry point for site annotation. |
| Annotation modes | Four `keep` modes shape the output columns: `all` (default, four columns), `overlap` (inside features only, drop position columns), `proximity` (all associations, drop `frac_position`), `metagene` (inside only, keep `frac_position`). |
| List columns | Parallel `CharacterList`, `IntegerList`, and `NumericList` columns in `rowData`: `feature_types`, `feature_names`, `rel_position`, `frac_position`. Element `j` across all columns refers to the same feature for site `i`. |
| `rel_position` | Signed, strand-aware distance in bp. `0` means inside the feature, negative means upstream, positive means downstream. Handles circular chromosomes. |
| `frac_position` | Fractional position in `[0, 1]` when inside a feature (TSS = 0, TTS = 1, strand-aware). `NA` when outside. |
| `features` | A `GRanges` of genomic features with required mcols `feature_type` and `name`. Defaults to `annotation(object)`; can be passed explicitly. |
| `window` | Search radius in bp around each site. All features within this distance are returned. Default `50`. |
| `metadata_cols` | Optional feature mcols passed through as parallel `CharacterList` columns named `<col>_values`. |
| `loadAnnotation()` | Exported loader for GFF3 and BED files. Standardizes mcols to `feature_type` and `name`, with optional `feature_subtype` and `transcription_unit` for EcoCyc GFF3. |
| `findMotifSites()` | Exported motif scanner. Searches both strands of a genome (FASTA, `DNAStringSet`, or `BSgenome`) for a motif, supporting IUPAC ambiguity codes, and returns a `GRanges` of all instances. |

## How it works

```mermaid
flowchart TD
    GFF[GFF3 / BED file] --> LA["loadAnnotation()"]
    LA --> StdGR[Standardized GRanges<br/>feature_type + name mcols]
    StdGR --> Const[commaData constructor<br/>metadata annotation slot]
    Const --> CD[commaData object]

    FASTA[FASTA / BSgenome] --> FM["findMotifSites()"]
    FM --> MotifGR[Motif sites GRanges]
    MotifGR --> Const

    CD --> AS["annotateSites()"]
    StdGR --> AS
    AS --> Expand[".expandSiteWindows()<br/>circular-aware window expansion"]
    Expand --> FO["findOverlaps()<br/>ignore.strand = TRUE"]
    FO --> Split["splitAsList()<br/>parallel list columns"]
    Split --> Keep[".applyKeepFilter()<br/>all / overlap / proximity / metagene"]
    Keep --> RowData[rowData annotation columns]
```

### Unified annotation backend

`.annotateSites_unified()` performs a single `findOverlaps()` call against features using expanded per-site windows, then computes all four parallel list columns from the hits:

1. `.expandSiteWindows()` builds a search `GRanges` per site spanning `position - window` to `position + window`. For circular chromosomes, windows crossing the origin are split into two segments so `findOverlaps()` can see both sides, and a `query_map` vector tracks which original site each expanded range belongs to.
2. `findOverlaps(expanded_windows, features, ignore.strand = TRUE)` finds all features within the window. Strand is ignored at the overlap stage and handled later when computing signed positions.
3. Duplicate (site, feature) pairs from split circular windows are removed.
4. `rel_position` is computed strand-aware: `0` when the site is inside the feature, otherwise signed by transcription direction. `.circularFeatureRelPosition()` adjusts distances for features that straddle the origin of a circular chromosome.
5. `frac_position` is `(site - TSS) / (width - 1)` clamped to `[0, 1]` for inside sites, `NA` outside. The denominator uses `pmax(width - 1, 1)` to avoid division by zero for 1-bp features.
6. `S4Vectors::splitAsList()` groups the per-hit values by site index into parallel `CharacterList`, `IntegerList`, and `NumericList` columns. Optional `metadata_cols` are split the same way as `<col>_values`.

### Keep filter

`.applyKeepFilter()` runs after the unified pass and uses `S4Vectors::mendoapply()` to subset all list columns in parallel while preserving typed `List` subclasses:

- `all`: return everything.
- `overlap`: keep only associations where `rel_position == 0`, drop `rel_position` and `frac_position`.
- `proximity`: keep all associations, drop `frac_position`.
- `metagene`: keep only inside associations, drop `rel_position`, keep `frac_position`.

### loadAnnotation

`R/load_annotation.R` detects format by extension (`.gff`/`.gff3` or `.bed`, optionally compressed), imports via `rtracklayer::import()`, and standardizes mcols:

- GFF3: the `type` column becomes `feature_type`; `Name` (or `ID`) becomes `name`. If the source already has a `feature_type` attribute (EcoCyc sigma factor identity), it is preserved as `feature_subtype`.
- BED: `feature_type` is set to `"region"`; the `name` column is used when present.

An optional `feature_types` argument filters to requested types (e.g., `c("gene", "CDS")`).

### findMotifSites

`R/find_motif_sites.R` loads genome sequences with `.loadGenomeSequences()` (FASTA, `BSgenome`, or `DNAStringSet`), then uses `Biostrings::matchPattern()` with `fixed = FALSE` to support IUPAC ambiguity codes. The forward strand is searched with the motif, the reverse strand with its reverse complement. Palindromic motifs (e.g., GATC) get both strands assigned at each position without duplication. The result is a sorted `GRanges` with a `motif` mcol, stored in `metadata(object)$motifSites` by the constructor.

## Integration points

- **Constructor**: `commaData()` calls `loadAnnotation()` when `annotation` is a file path and `findMotifSites()` when `motif` is supplied, storing results in `metadata(object)$annotation` and `metadata(object)$motifSites`. See [commaData container](systems--comma-data).
- **Accessors**: `annotation(object)` returns the stored feature `GRanges` used as the default `features` argument to `annotateSites()`.
- **Metagene plots**: `frac_position` from `annotateSites(..., keep = "metagene")` drives metagene and TSS profile plots. See [Analysis workflow](features--analysis-workflow).
- **Parsers**: motif context (`motif` in `rowData`) comes from the modkit parser, not from annotation. `findMotifSites()` is a separate genome-wide scan stored in metadata. See [Data parsers](systems--parsers).
- **Architecture**: the annotation stage sits between construction and differential testing in the pipeline. See [Architecture](overview--architecture).
- **Design rationale**: the all-associations-not-nearest decision and the list-column storage choice are discussed in [Design decisions](background--design-decisions).

## Entry points for modification

- **Add an annotation mode**: extend the `keep` argument in `annotateSites()` and add a branch in `.applyKeepFilter()`. Preserve parallelism across all list columns using `mendoapply()`.
- **Support a new annotation format**: add a branch in `.annotationFileExt()` and `.standardizeAnnotationMcols()` in `R/load_annotation.R`. The standardized output must always include `feature_type` and `name` mcols.
- **Change the window logic**: edit `.expandSiteWindows()`. Preserve circular chromosome handling and keep `query_map` aligned with the expanded ranges.
- **Add a per-feature metric**: compute it in `.annotateSites_unified()` from the hit vectors, then split it with `splitAsList()` using the same `site_factor` so it stays parallel with the existing columns.
- **Change motif search**: edit `R/find_motif_sites.R`. Keep both-strand search and palindrome deduplication. Do not change the `motif` mcol name without updating downstream consumers.

## Key source files

| File | Role |
|------|------|
| `R/annotateSites.R` | `annotateSites()`, `.annotateSites_unified()`, `.expandSiteWindows()`, `.circularFeatureRelPosition()`, `.applyKeepFilter()` |
| `R/load_annotation.R` | `loadAnnotation()`, `.annotationFileExt()`, `.standardizeAnnotationMcols()` |
| `R/find_motif_sites.R` | `findMotifSites()` genome-wide motif scanner |

## Contributors

- Carl
