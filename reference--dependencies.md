# Dependencies

commaKit declares hard dependencies in `Imports` and optional capabilities in `Suggests`. The split keeps the install footprint small: a user who only imports modkit data and runs the default analysis does not need limma, methylKit, or the annotation/enrichment databases. Optional packages are required only when the corresponding code path is used.

## Imports (required)

| Package | Used for |
|---|---|
| `BiocGenerics` | `annotation()`, `start()`, `strand()` generics |
| `GenomicRanges` | `GRanges`, `findOverlaps()`, `mcols()`, overlap-based site alignment |
| `GenomeInfoDb` | `Seqinfo`, `seqinfo()`, `seqlengths()`, genome sizes |
| `IRanges` | `CharacterList`, `IntegerList`, `NumericList`, `IRanges`, `coverage()` |
| `S4Vectors` | `DataFrame`, `metadata()`, `queryHits`/`subjectHits`, `splitAsList` |
| `SummarizedExperiment` | `RangedSummarizedExperiment` base class, `assay()`, `rowData()`, `rowRanges()` |
| `zoo` | `rollapply()` in `slidingWindow()` |
| `ggplot2` | All eight `plot_*` functions |
| `grDevices` | Color utilities (`col2rgb`, `hcl`, `rgb`) |
| `methods` | S4 class machinery (`setClass`, `setValidity`, `setMethod`, `new`) |
| `stats` | `glm()`, `prcomp()`, `p.adjust()`, `aggregate()`, `loess()`, `model.matrix()` |
| `utils` | `read.table()` in parsers |

R >= 4.3.0 is required. CI is pinned to R 4.5.

## Suggests (optional)

| Package | Used for |
|---|---|
| `methylKit` | `diffMethyl(method = "methylkit")` backend |
| `limma` | `diffMethyl(method = "limma")` and `"quasi_f"` backends (`lmFit`, `eBayes`, `squeezeVar`) |
| `clusterProfiler` | `enrichMethylation()` GO/KEGG ORA and GSEA |
| `KEGGREST` | `buildKEGGGeneIDMap()` and `buildKEGGTermGene()` offline KEGG mapping |
| `org.EcK12.eg.db` | GO analysis example for *E. coli* K-12 |
| `AnnotationDbi` | OrgDb key mapping for enrichment |
| `Rsamtools` | Dorado BAM parsing (`.parseDorado()`) |
| `BSgenome` | Genome sequence input for `findMotifSites()` |
| `Biostrings` | `DNAStringSet` genome input |
| `rtracklayer` | `loadAnnotation()` GFF3/BED import |
| `patchwork` | Multi-panel plot composition (graceful degradation when absent) |
| `DelayedArray` | DelayedArray assay behavior |
| `curl` | Sentry error forwarding (optional, in `R/logger.R`) |
| `scales` | Plot axis formatting |
| `tibble` | Tibble coercion in helpers |
| `testthat` (>= 3.0.0) | Test framework (edition 3) |
| `BiocStyle` | Vignette styling |
| `knitr` | Vignette builder |
| `rmarkdown` | Vignette rendering |
| `lintr` | Static analysis (CI and pre-commit) |

## Tools and dev dependencies

- `styler` - code formatting (tidyverse style, 2-space indent, 80-char width).
- `devtools` - `test()`, `document()`, `check()`, `install_github()`.
- `renv` - pinned local library (`renv.lock`).
- `pre-commit` (>= 3.2.0) - local hooks wrapping `dev/precommit.R` and `inst/scripts/readiness-checks.R`.

## No tidyverse

commaKit deliberately does not depend on `tidyverse`. The [patterns](how-to-contribute--patterns-and-conventions) prefer base R, Bioconductor APIs, or explicit narrow dependencies. Where `dplyr` is used for a specific verb, it is called with an explicit namespace (`dplyr::rename()`, `dplyr::count()`) to avoid masking.

## Related

- [Getting started](overview--getting-started) - install instructions.
- [Tooling](how-to-contribute--tooling) - build, lint, and CI tooling.
- [DESCRIPTION](https://github.com/carl-stone/commaKit/blob/main/DESCRIPTION) - the canonical dependency list.
