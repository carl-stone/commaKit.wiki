# Fun facts

A few things about commaKit that are more curiosity than reference.

## Three names, one package

The package has been renamed twice. It started as **CoMMA** (Comparison of Microbial Methylated Adenines), became **comma** (Comparative Methylomics for Microbial Analysis) when it broadened beyond adenine methylation, and is now **commaKit** (Comparative Microbial Methylomics Analysis Kit). Through all three names the core S4 class kept the name `commaData` and the example dataset kept the name `comma_example_data`, so user code written against the class survived every rename. The package documentation is even aliased so that `?comma` still resolves (`@aliases commaKit comma` in `R/commaKit-package.R`).

## The lucky seed is 1312

The synthetic example dataset is regenerated deterministically by `data-raw/create_example_data.R` with `set.seed(1312)`. Every one of the 588 sites, six samples, and 30 ground-truth differentially methylated sites is reproducible from that one number.

## The example genome is fictional

`comma_example_data` lives on a chromosome called `chr_sim`, a 100 kb synthetic sequence with synthetic gene names (`geneA`, `geneB`, and so on). This is deliberate: because the genes are fictional, real GO/KEGG enrichment against them returns nothing, which is why the enrichment examples use a hand-written `TERM2GENE` table. See [Enrichment](features--enrichment).

## The biggest file is enrichment

At 1,582 lines, `R/enrichment.R` is by far the largest source file, roughly 13% of all R code, and it has the largest test file to match (`test-enrichMethylation.R`, 1,204 lines). Most of that bulk is the offline KEGG mapping machinery built to avoid hammering the KEGG API one pathway at a time.

## coverage() means two different things

`coverage()` is an established Bioconductor generic (from IRanges) that computes genomic coverage as an Rle. commaKit originally overloaded it to return the coverage assay matrix, then thought better of it: `siteCoverage()` is now the real accessor and `coverage(commaData)` survives only as a deprecated wrapper that even rejects IRanges-style arguments like `shift` and `width`. See [Accessors and filtering](features--accessors-and-filtering).

## CI is frozen at R 4.5 on purpose

Continuous integration is pinned to R 4.5 because the S4Vectors C API breaks under R 4.6.0 and Bioconductor had not patched it at the time. This is documented as gotcha G-002 and does not affect users, only the CI environment. See [Debugging](how-to-contribute--debugging).

## No TODO backlog in the source

A scan of `R/` and `tests/` finds zero `TODO`, `FIXME`, or `HACK` comments. The repository even enforces this: a pre-commit hook (`readiness-debt-markers`) requires an issue link for any debt marker that is introduced. Durable notes live in the `dev/knowledge/` bundle and Linear instead of inline comments.
