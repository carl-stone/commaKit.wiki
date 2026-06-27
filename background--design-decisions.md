# Design decisions

commaKit has 14 recorded architectural and API decisions (D-001 through D-014) that explain why the package behaves the way it does, plus a short ADR log under `docs/adr/` for parser and documentation contracts. When tempted to change something, check here first to understand the rationale. The source of truth for the numbered decisions is `dev/knowledge/design-decisions.md`.

## D-001: diffMethyl loops by mod_context, not mod_type

**Decision:** Differential methylation tests each `mod_context` (mod_type x motif combination) independently, not each `mod_type`.

**Rationale:** Different modification contexts are biologically distinct. 6mA at GATC (Dam methyltransferase) and 6mA at ACCACC are not the same signal. Pooling them would create spurious associations.

**Consequence:** Multiple testing correction is genome-wide across all mod_contexts, not per-mod_type.

**Do not change without:** Understanding the statistical implications and consulting Carl.

## D-002: Effect sizes on beta scale (0-1), not M-value scale

**Decision:** `dm_delta_beta` is always reported on the beta scale (0-1), even when the backend uses M-values internally (limma method).

**Rationale:** Biologists think in methylation percentages. A delta_beta of 0.2 means 20 percentage points difference. M-values are log-odds and harder to interpret.

**Consequence:** Limma backend transforms back to beta scale after fitting on M-values.

**Do not change:** User-facing results must always be on beta scale.

## D-003: Multiple testing correction is genome-wide

**Decision:** All p-values from `diffMethyl()` are corrected together across all mod_contexts in a single call to `p.adjust()`.

**Rationale:** Each site is a hypothesis test. The family of tests is all sites tested in that `diffMethyl()` call. Correcting per-mod_context would artificially lower the bar for rare modifications.

**Consequence:** If you have 393 6mA sites and 195 5mC sites, all 588 p-values are corrected together.

**Do not change without:** Statistical justification and consulting Carl.

## D-004: annotateSites uses list-columns

**Decision:** `annotateSites()` stores all overlapping/nearby features per site as list-columns (`CharacterList`, `IntegerList`, `NumericList`), not a single match per site.

**Rationale:** Bacterial genomes are densely annotated. A single site can overlap a gene, a promoter, a TF binding site, and an operon. Forcing a single match loses information.

**Consequence:** `feature_types`, `feature_names`, `rel_position`, `frac_position` are all list-columns. Intergenic sites have length-0 entries. Never revert to `!duplicated()` or `distanceToNearest()` single-match.

**Do not change:** This is core to how annotation works. The test suite enforces list-column types.

## D-005: enrichment supports gene_role = target/regulator/both

**Decision:** `enrichMethylation()` distinguishes between target genes (where DM sites overlap gene bodies) and regulator genes (whose products bind near DM sites).

**Rationale:** Methylation can affect gene expression (target) or protein binding (regulator). These are different biological questions with different background universes.

**Consequence:** `gene_role = "target"` uses all genes as background. `gene_role = "regulator"` uses only regulators of that type. `gene_role = "both"` runs both analyses separately.

**Do not change:** The semantics are intentional and documented.

## D-006: KEGG uses offline path with 2 bulk API calls

**Decision:** KEGG enrichment uses pre-built term-to-gene mappings via `buildKEGGTermGene()` and `buildKEGGGeneIDMap()`, not one HTTP request per pathway.

**Rationale:** KEGG REST API has rate limits. A typical organism has 100+ pathways. One request per pathway exceeds limits and crashes the analysis.

**Consequence:** `buildKEGGTermGene()` fires 2 API calls and caches to RDS. `buildKEGGGeneIDMap()` fires 1 API call and caches to RDS. `enrichMethylation()` then uses offline mapping with no network.

**Do not change:** The offline path is the recommended approach. The online path exists but is fragile.

## D-007: commaData extends RangedSummarizedExperiment

**Decision:** The core data container is an S4 class extending `RangedSummarizedExperiment` (migrated from `SummarizedExperiment` in Schema v2, PR #100).

**Rationale:** Idiomatic for Bioconductor. `RangedSummarizedExperiment` stores genomic positions as `GRanges` in `rowRanges()`, enabling native `findOverlaps()`-based operations.

**Consequence:** Genomic positions stored in `rowRanges()` as 1-bp `GRanges`. `methylation()` and `siteCoverage()` are assay accessors. `siteInfo()` provides backward-compatible flat DataFrame access. Genome info from `Seqinfo`. Annotation and motif sites stored in `metadata()`.

**Do not change:** Core to the package architecture.

## D-008: Modification-type agnostic by design

**Decision:** Every function must work for 6mA, 5mC, 4mC, and any future modification type. No hardcoding for specific types.

**Rationale:** The field is evolving. New modifications may become relevant. The package should not assume a fixed set.

**Consequence:** No `if (mod_type == "6mA")` special cases in core logic. `modTypes(object)` returns what is present, not a fixed list. Statistical backends must handle any mod_type string.

**Do not change:** This is a core design principle.

## D-009: Genome size from Seqinfo, never hardcoded

**Decision:** Any function that needs chromosome length must get it from `seqinfo(object)` (via `seqlengths()`), never hardcode values.

**Rationale:** Different organisms have different genomes. Hardcoding E. coli values would break for Helicobacter or Mycobacterium.

**Consequence:** `slidingWindow()` uses `seqlengths()` for boundary handling. `plot_genome_track()` uses `seqlengths()` for axis limits. Tests use synthetic 100 kb chromosome, not real values.

**Do not change:** This is a core design principle.

## D-010: Parameter naming convention

**Decision:**
- Analysis functions: `verbNoun()` camelCase (e.g., `annotateSites`, `diffMethyl`)
- Plot functions: `plot_noun()` snake_case (e.g., `plot_volcano`, `plot_pca`)
- Arguments: `snake_case` (e.g., `mod_type`, `min_coverage`)
- Internal functions: `.` prefix (e.g., `.parseBetaValues`)

**Rationale:** Follows established R conventions. Analysis functions are actions, plots are nouns, arguments are descriptive.

**Do not change:** Consistency matters for user experience.

## D-011: mod_context derived on demand, not stored

**Decision:** `mod_context` is computed from `mod_type` and `motif` columns via `modContexts()` accessor, not stored as a persistent column in `mcols(rowRanges())`.

**Rationale:** Storing a derived column creates a denormalization risk. If `mod_type` or `motif` changes, the stored `mod_context` could become stale. Deriving on demand guarantees consistency.

**Consequence:** Use `modContexts(object)` to get unique mod_context strings, not `mcols(rowRanges(object))$mod_context`.

**Do not change without:** Understanding the Schema v2 migration rationale (issue #95).

## D-012: Alignment by genomic position, not string keys

**Decision:** All alignment between sites uses `findOverlaps()` on `GRanges` with `mod_type`/`motif` matching, not row names or string keys.

**Rationale:** String-key alignment is fragile (separator collisions, formatting inconsistencies). `GRanges`-based alignment is mathematically correct and leverages Bioconductor infrastructure.

**Consequence:** Assay matrices should not be used as the alignment authority. `site_key` is a computed display column only, with format `chrom:position:strand:mod_type:motif`.

**Do not change without:** Understanding the no-rownames alignment design (PR #117, #105).

## D-013: Assay layers are additive, named, and defaulted by role

**Decision:** Assay layers are stored as named `SummarizedExperiment` assays, with a registry in `metadata(object)$assay_provenance` and default role mapping in `metadata(object)$assay_defaults`.

**Rationale:** Follows the spirit of DESeq2 and Seurat-style layered assays: raw observations stay present, derived layers are added under explicit names, and a role can point at the current/default layer without deleting older versions.

**Consequence:** Core raw assays (`methylation`, `coverage`, `mod_counts`, `canonical_counts`) remain stable. Derived assays must use unique names unless overwrite is explicit. `assayLayers()` is the public registry view. Internal layer writers should use `.addAssayLayer()`.

**Do not change without:** Preserving raw-layer immutability and multi-version derived-layer behavior.

## D-014: diffMethyl results are named result layers with a compatibility mirror

**Decision:** Each `diffMethyl()` run can be stored as a named result layer in `metadata(object)$diffMethyl_results`, with provenance in `metadata(object)$diffMethyl_result_layers` and the active/default run tracked by `metadata(object)$diffMethyl_default_result`.

**Rationale:** Differential methylation outputs are site-level result tables, not site-by-sample assays. Named result layers let multiple methods, thresholds, or filters coexist without pretending p-values are assay matrices. The current/default result is still mirrored into bare `dm_*` columns in `rowData` for backward compatibility.

**Consequence:** Repeated unnamed `diffMethyl()` calls replace the compatibility `"diffMethyl"` layer. Explicitly named runs must use unique names unless `overwrite = TRUE`. `resultLayers()` is the public registry view. `results()` and `filterResults()` default to the active result layer.

**Do not change without:** Preserving backward compatibility for bare `dm_*` columns and preserving named multi-run access.

## Architecture decision records (ADRs)

Alongside the `D-001`..`D-014` decisions in `dev/knowledge/design-decisions.md`, the repository keeps a short ADR log under `docs/adr/`. These records capture parser and documentation contracts decided during the 2026 parser-hardening work, plus the dependency-boundary policy in ADR `0005`. They follow the single-context domain-doc layout described in `docs/agents/domain.md` (root `CONTEXT.md` plus `docs/adr/`).

| ADR | Decision | Consequence |
|---|---|---|
| [`0001`](https://github.com/carl-stone/commaKit/blob/main/docs/adr/0001-modkit-bedmethyl-delimiters.md) | Support safe modkit bedMethyl delimiter variants (all-tab and modkit mixed-delimiter) only while support stays small and well-tested | The parser must preserve field structure to detect blank required fields instead of repairing them by column shifting |
| [`0002`](https://github.com/carl-stone/commaKit/blob/main/docs/adr/0002-modkit-counts-authoritative.md) | Treat modkit count fields as authoritative for coverage and beta | Beta is computed from `Nmod / Nvalid_cov`, not the `fraction_modified` column; zero-coverage rows are dropped by the coverage filter, not by a missing fraction |
| [`0003`](https://github.com/carl-stone/commaKit/blob/main/docs/adr/0003-dorado-read-site-terminology.md) | Distinguish Dorado read-level skips from call-level drops | Docs reserve `site` for mapped reference positions; unmappable modified-base calls are dropped without implying the whole read was skipped |
| [`0004`](https://github.com/carl-stone/commaKit/blob/main/docs/adr/0004-update-durable-knowledge-with-code.md) | Update durable knowledge in the same branch as code/behavior changes | PRs that change project state, coverage, or user-facing contracts also update `dev/knowledge/`, `CONTEXT.md`, or ADRs |
| [`0005`](https://github.com/carl-stone/commaKit/blob/main/docs/adr/0005-keep-dev-tools-out-of-package-dependencies.md) | Keep developer-only tools (`styler`, `devtools`, `roxygen2`, `pkgdown`, `BiocCheck`, `languageserver`, `httpgd`) out of `DESCRIPTION` | `DESCRIPTION` stays the package-first install/check contract; contributor tools are installed via the devcontainer, pre-commit setup, and dedicated CI gates, and `Rsamtools` moved to `Suggests` with a `requireNamespace()` guard in the Dorado parser |

The terms these ADRs rely on (`modkit bedMethyl input`, `modkit count fields`, `site`, `read position`, `modified-base call`, `durable knowledge`) are defined in the root `CONTEXT.md` domain glossary.

## See also

- [Architecture](overview--architecture) -- system design overview
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) -- coding conventions derived from these decisions
- [Data models](reference--data-models) -- commaData class schema
