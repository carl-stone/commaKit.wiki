# Fun facts

A handful of quirks and coincidences from the commaKit codebase.

## The seed is 1312

The synthetic example dataset is generated with a deterministic RNG seed of **1312**. That number has cultural significance in punk and anarchist circles (referencing the "1312" acronym for ACAB), which makes it an unusually charged choice for a Bioconductor package. Whatever the motivation, it guarantees reproducible example data across machines and sessions.

## Three names, one package

commaKit has worn three names. It launched in **June 2022** as **CoMMA** (Comparison of Microbial Methylated Adenines), was renamed to **comma** in **June 2022** with the v0.2.0 historical release, and finally became **commaKit** in **March 2026** as part of the schema v2 rewrite. The rename to commaKit was meant to disambiguate the package from the common punctuation mark and signal its toolkit scope.

## A three-year nap

Development effectively stopped in **February 2023** after a single trailing commit, then resumed in **March 2026** with 98 commits in that month alone. That is a three-year dormancy followed by one of the most intense bursts of activity in the project's history. The post-gap revival accounts for roughly 86% of all commits.

## Zero TODOs, zero FIXMEs

The entire codebase contains **zero** TODO or FIXME comments. Not in the 11,060 lines of R source, not in the 11,907 lines of tests, not anywhere. Either the authors are unusually disciplined, or unfinished work lives somewhere other than inline comments.

## One file bigger than some whole packages

`R/enrichment.R` is **1,562 lines** long, more than three times the size of the next-largest file (`R/accessors.R` at 884 lines). That single file is larger than some entire small CRAN packages. It is also larger than the combined size of the 11 durable-knowledge markdown files under `dev/knowledge/`.
