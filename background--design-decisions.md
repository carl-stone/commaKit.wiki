# Design decisions

Active contributors: Carl Stone

This page summarizes the 14 architecture and API decisions recorded in `dev/knowledge/design-decisions.md`. Each entry gives the decision, its rationale, and the consequence that follows from it. That file remains the source of truth, including the "do not change without" guidance for each decision. Many of these decisions are also enforced as core contracts in [patterns and conventions](how-to-contribute--patterns-and-conventions).

## Statistics and analysis

### D-001: diffMethyl loops by mod_context, not mod_type

- **Decision:** Differential methylation tests each `mod_context` (a `mod_type` x `motif` combination) independently rather than each `mod_type`.
- **Rationale:** Different contexts are biologically distinct. 6mA at GATC (Dam methyltransferase) is not the same signal as 6mA at ACCACC. Pooling them creates spurious associations.
- **Consequence:** A site that is `6mA_GATC` is never tested in the `5mC_CCWGG` model. See [Differential methylation](features--differential-methylation).

### D-002: Effect sizes on the beta scale (0-1)

- **Decision:** `dm_delta_beta` is always reported on the beta scale, even when a backend fits on M-values internally.
- **Rationale:** Biologists read methylation as percentages; a delta_beta of 0.2 means a 20 percentage-point difference. M-values are log-odds and harder to interpret.
- **Consequence:** The limma backend transforms results back to the beta scale after fitting.

### D-003: Multiple-testing correction is genome-wide

- **Decision:** All p-values from a single `diffMethyl()` call are corrected together across every `mod_context` in one `p.adjust()`.
- **Rationale:** The family of tests is all sites tested in that call. Correcting per-context would artificially lower the bar for rare modifications.
- **Consequence:** 393 6mA sites plus 195 5mC sites means all 588 p-values are corrected together.

### D-005: enrichment supports gene_role = target / regulator / both

- **Decision:** `enrichMethylation()` distinguishes target genes (DM sites overlap gene bodies) from regulator genes (whose products bind near DM sites).
- **Rationale:** Methylation can affect expression (target) or binding (regulator); these are different questions with different background universes.
- **Consequence:** `target` uses all genes as background, `regulator` uses only regulators of that type, and `both` runs both analyses. See [Enrichment analysis](features--enrichment-analysis).

### D-006: KEGG uses an offline path with 2 bulk API calls

- **Decision:** KEGG enrichment uses pre-built term-to-gene mappings from `buildKEGGTermGene()` and `buildKEGGGeneIDMap()` rather than one HTTP request per pathway.
- **Rationale:** The KEGG REST API is rate-limited; one request per pathway for 100+ pathways exceeds limits and crashes the analysis.
- **Consequence:** `buildKEGGTermGene()` fires 2 calls and caches to RDS, `buildKEGGGeneIDMap()` fires 1 call, and `enrichMethylation(kegg_term2gene = ...)` then runs with no network access.

## Data model and class

### D-007: commaData extends RangedSummarizedExperiment

- **Decision:** The core container is an S4 class extending `RangedSummarizedExperiment`, migrated from `SummarizedExperiment` in Schema v2 (PR #100).
- **Rationale:** It is idiomatic for Bioconductor, stores positions as `GRanges` in `rowRanges()` for native `findOverlaps()`, and matches the pattern users know from DESeq2 and edgeR.
- **Consequence:** Positions are 1-bp `GRanges`; `methylation()` and `siteCoverage()` are assay accessors; `siteInfo()` gives flat DataFrame access; genome info comes from `Seqinfo`; annotation and motif sites live in `metadata()`. See [commaData](primitives--commadata) and [Migration context](background--migration-context).

### D-008: Modification-type agnostic by design

- **Decision:** Every function must work for 6mA, 5mC, 4mC, and any future modification type, with no hardcoding for specific types.
- **Rationale:** The field is evolving and new modifications may become relevant; the package should not assume a fixed set.
- **Consequence:** No `if (mod_type == "6mA")` special cases; `modTypes(object)` returns what is present; statistical backends accept any `mod_type` string.

### D-009: Genome size from Seqinfo, never hardcoded

- **Decision:** Any function needing a chromosome length reads it from `seqinfo(object)` via `seqlengths()`.
- **Rationale:** Organisms differ; hardcoding E. coli values would break for Helicobacter or Mycobacterium.
- **Consequence:** `slidingWindow()` and `plot_genome_track()` read `seqlengths()` for boundaries and axes; tests use a synthetic 100 kb chromosome. See [Regional analysis and export](features--regional-analysis-and-export).

### D-011: mod_context derived on demand, not stored

- **Decision:** `mod_context` is computed from `mod_type` and `motif` via `modContexts()` rather than stored as a persistent column in `mcols(rowRanges())`.
- **Rationale:** Storing a derived column risks denormalization; if `mod_type` or `motif` changes, a stored `mod_context` could go stale.
- **Consequence:** Use `modContexts(object)`, not `mcols(rowRanges(object))$mod_context`. See [Sites and mod_context](primitives--sites-and-mod-context).

### D-012: Alignment by genomic position, not string keys

- **Decision:** All site alignment uses `findOverlaps()` on `GRanges` with `mod_type`/`motif` matching, never row names or string keys.
- **Rationale:** String-key alignment is fragile (separator collisions, formatting drift); `GRanges` alignment is correct and uses Bioconductor infrastructure.
- **Consequence:** Assay matrices are not the alignment authority. `site_key` is a display-only column with the stable format `chrom:position:strand:mod_type:motif`.

## API surface and layering

### D-010: Parameter and function naming conventions

- **Decision:** Analysis functions use `verbNoun()` camelCase, plot functions use `plot_noun()` snake_case, arguments use snake_case, and internal functions use a `.` prefix.
- **Rationale:** Follows established R conventions; actions read as verbs, plots as nouns, arguments as descriptors.
- **Consequence:** Examples include `annotateSites()`, `diffMethyl()`, `plot_volcano()`, `mod_type`, `min_coverage`, and `.parseBetaValues()`. See [patterns and conventions](how-to-contribute--patterns-and-conventions).

### D-013: Assay layers are additive, named, and defaulted by role

- **Decision:** Assay layers are stored as named assays with a registry in `metadata(object)$assay_provenance` and default role mapping in `metadata(object)$assay_defaults`.
- **Rationale:** Following DESeq2 and Seurat-style layered assays, raw observations stay present while derived layers are added under explicit names, so multiple transformations coexist for audit and comparison.
- **Consequence:** Core raw assays (`methylation`, `coverage`, `mod_counts`, `canonical_counts`) stay stable; derived assays need unique names unless overwrite is explicit; `assayLayers()` is the public registry view; internal writers use `.addAssayLayer()`. See [Assay layers](primitives--assay-layers).

### D-014: diffMethyl results are named result layers with a compatibility mirror

- **Decision:** Each `diffMethyl()` run can be stored as a named result layer in `metadata(object)$diffMethyl_results`, with provenance and a tracked default run, while the active run is mirrored into bare `dm_*` columns in `rowData`.
- **Rationale:** DM outputs are site-level result tables, not site-by-sample assays. Named layers let multiple methods or thresholds coexist, and the `dm_*` mirror keeps `results()`, plotting, enrichment, and downstream code working.
- **Consequence:** Repeated unnamed calls replace the `"diffMethyl"` compatibility layer; named runs need unique names unless `overwrite = TRUE`; `resultLayers()` lists available runs; `results()` and `filterResults()` default to the active layer and can retrieve older named layers. See [Result layers](primitives--result-layers).

## Annotation

### D-004: annotateSites uses list-columns

- **Decision:** `annotateSites()` stores all overlapping or nearby features per site as list-columns (`CharacterList`, `IntegerList`, `NumericList`), not a single match.
- **Rationale:** Bacterial genomes are densely annotated; a single site can overlap a gene, a promoter, a TF binding site, and an operon, and forcing a single match loses information.
- **Consequence:** `feature_types`, `feature_names`, `rel_position`, and `frac_position` are list-columns; intergenic sites have length-0 entries (test with `lengths(col) == 0`); never revert to `!duplicated()` or single-match `distanceToNearest()`. See [Site annotation](features--site-annotation).

## Related pages

- [Pitfalls and danger zones](background--pitfalls)
- [Migration context](background--migration-context)
- [Primitives](primitives)
