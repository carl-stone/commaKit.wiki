# Design decisions

commaKit records architectural and API decisions as numbered records (D-001
through D-015) in `dev/knowledge/design-decisions.md`. This page summarizes
each decision so contributors understand why the code behaves the way it does
before changing it. The full records include rationale, consequences, and a
"do not change without" clause for each.

## Data model and alignment

### D-007: commaData extends RangedSummarizedExperiment

The core container is an S4 class extending
`RangedSummarizedExperiment` (migrated from `SummarizedExperiment` in Schema
v2). Genomic positions live in `rowRanges()` as 1-bp `GRanges`, enabling
native `findOverlaps()` operations. See
[commaData](primitives--commadata).

### D-012: Alignment by genomic position, not string keys

All site alignment uses `findOverlaps()` on `GRanges` with explicit
`mod_type`/`motif` matching, never row names or `site_key` strings. `site_key`
is a computed display label only.

### D-011: mod_context derived on demand, not stored

`mod_context` is computed from `mod_type` and `motif` via `modContexts()`,
not stored as a persistent column. This avoids denormalization: if either
field changes, the derived value is always consistent.

### D-013: Assay layers are additive, named, and defaulted by role

Raw assays are immutable. Derived layers are added under unique names with
provenance in `metadata(object)$assay_provenance`, and default role mapping in
`metadata(object)$assay_defaults`. Internal writers use `.addAssayLayer()`.
See [Assay layers](primitives--assay-layers).

### D-014: diffMethyl results are named result layers with a compatibility mirror

Each `diffMethyl()` run can be stored as a named result layer in
`metadata(object)$diffMethyl_results`. The active run mirrors into bare `dm_*`
columns in `rowData` so existing `results()` and plotting code keeps working.
See [Result layers](primitives--result-layers).

## Analysis and statistics

### D-001: diffMethyl loops by mod_context, not mod_type

Differential methylation tests each `mod_context` (mod_type x motif)
independently. Different contexts are biologically distinct; pooling them
would create spurious associations. See
[Differential methylation](features--differential-methylation).

### D-002: Effect sizes on beta scale (0-1)

`dm_delta_beta` is always reported on the beta scale, even when the backend
fits on M-values (limma). Biologists think in methylation percentages.

### D-003: Multiple testing correction is genome-wide

All p-values from one `diffMethyl()` call are corrected together across all
mod_contexts in a single `p.adjust()`. Correcting per-context would
artificially lower the bar for rare modifications.

### D-015: dm_padj is commaKit's adjusted p-value, not a backend q-value

`dm_padj` is the backend-independent adjusted p-value for the full testing
family. Backend q-values (methylKit) live only in backend-specific columns
like `dm_methylkit_qvalue`.

## Annotation and enrichment

### D-004: annotateSites uses list-columns

`annotateSites()` stores all overlapping/nearby features per site as
`CharacterList`/`IntegerList`/`NumericList`, not a single match. Bacterial
genomes are densely annotated; a single site can overlap a gene, a promoter,
and a TF binding site. See [Annotation](features--annotation).

### D-005: enrichment supports gene_role = target/regulator/both

`enrichMethylation()` distinguishes target genes (DM sites overlap gene
bodies) from regulator genes (whose products bind near DM sites). Each has a
different background universe. See [Enrichment](features--enrichment).

### D-006: KEGG uses offline path with 2 bulk API calls

KEGG enrichment uses pre-built term-to-gene mappings via
`buildKEGGTermGene()` (2 API calls, cached to RDS) instead of one request per
pathway. The KEGG REST API rate-limits at roughly 100+ pathways per organism.

## Cross-cutting principles

### D-008: Modification-type agnostic by design

Every function must work for 6mA, 5mC, 4mC, and future types. No
`if (mod_type == "6mA")` special cases in core logic.

### D-009: Genome size from Seqinfo, never hardcoded

Any function needing chromosome length reads it from `seqlengths(object)`,
never hardcodes organism-specific values.

### D-010: Parameter naming convention

Analysis functions use `verbNoun()` camelCase (`annotateSites`,
`diffMethyl`). Plot functions use `plot_noun()` snake_case (`plot_volcano`,
`plot_pca`). Arguments use snake_case (`mod_type`, `min_coverage`). Internal
functions use a `.` prefix (`.parseModkit`). See
[Patterns and conventions](how-to-contribute--patterns-and-conventions).

## Adding new decisions

When making a significant design or API decision, add a `D-NNN` entry to
`dev/knowledge/design-decisions.md` with Decision, Rationale, Consequence, and
a "Do not change without" clause. Update the knowledge card in the same change
as the code.
