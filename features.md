# Features

commaKit's capabilities are organized as a workflow: import caller output into a `commaData` object, then annotate, test, summarize, and visualize it. Each page below documents one stage of that workflow, all operating on the shared [commaData object](primitives--commadata).

## The workflow

```mermaid
graph LR
    IMP[Data import] --> ACC[Accessors and filtering]
    ACC --> ANN[Annotation]
    ACC --> DM[Differential methylation]
    ANN --> DM
    DM --> ENR[Enrichment]
    ANN --> ENR
    ACC --> QC[QC and diagnostics]
    ACC --> REG[Regional analysis and export]
    DM --> VIS[Visualization]
    ACC --> VIS
```

## Pages

| Feature | What it covers |
|---|---|
| [Data import](data-import/index.md) | The `commaData()` constructor and the [modkit](data-import/modkit.md), [Dorado](data-import/dorado.md), and [Megalodon](data-import/megalodon.md) parsers. |
| [Accessors and filtering](features--accessors-and-filtering) | Typed accessors, `siteInfo()`, `siteCoverage()`, `filterSites()`, and `[` subsetting. |
| [Annotation](features--annotation) | `annotateSites()` list-column mapping of sites to genomic features. |
| [Differential methylation](differential-methylation/index.md) | `diffMethyl()` per-context testing, `results()`/`filterResults()`, and [statistical backends](differential-methylation/backends.md). |
| [Enrichment](features--enrichment) | GO/KEGG ORA and GSEA over target and regulator genes. |
| [QC and diagnostics](features--qc-diagnostics) | `methylomeSummary()`, `coverageDepth()`, `varianceByDepth()`, `mValues()`. |
| [Regional analysis and export](features--regional-analysis) | `slidingWindow()`, `summarizeRegions()`, `writeBED()`. |
| [Visualization](features--visualization) | The eight `plot_*` ggplot functions. |

## Cross-cutting conventions

Every feature respects the same contracts: analyses run per `mod_context`, sites align by `GenomicRanges::findOverlaps()`, genome sizes come from `Seqinfo`, and functions accept `mod_type` / `motif` / `mod_context` filters. See [Patterns and conventions](how-to-contribute--patterns-and-conventions) and [Design decisions](background--design-decisions).
