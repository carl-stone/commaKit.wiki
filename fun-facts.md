# Fun facts

A short collection of genuinely interesting, factual details about commaKit. For the full story behind these, see the [lore](lore) page.

## The package has been renamed twice

The project has carried three names. It started as **CoMMA** ("Comparison of Microbial Methylated Adenines"), became **comma** ("Comparative Methylomics for Microbial Analysis", also described as Comparative Microbial Methylomics), and is now **commaKit** ("Comparative Microbial Methylomics Analysis Kit"). Through both renames, the exported `commaData` class and the `comma_example_data` dataset kept their original names so that existing code would keep working.

## The example data is seeded with 1312

The synthetic example dataset is generated deterministically. `data-raw/create_example_data.R` fixes the random seed at 1312, so the simulated genome, samples, and methylation values are reproducible from run to run.

## There is more test code than package code

The test suite is larger than the package it tests: 12,621 lines of tests against 11,748 lines of R source, a ratio of roughly 1.07 to 1. It is unusual for an R package to ship with more test lines than implementation lines.

## The version number went down

Informal historical labels in `NEWS.md` climbed as high as 0.6.0 during Bioconductor preparation. When the Schema v2 data model became the new baseline, the version was deliberately reset downward to 0.2.0. The number 0.99.0 is reserved for the eventual Bioconductor submission.

## coverage() is deprecated on purpose

`coverage()` on a `commaData` object is a deprecated compatibility wrapper, and `siteCoverage()` is preferred. This is intentional: `coverage()` already has an established and different meaning in Bioconductor (`IRanges::coverage()`), so the package avoids overloading it.

## CI is pinned to an older R

Continuous integration pins R 4.5 (with Bioconductor 3.22) rather than tracking the newest release. The reason is compatibility: the S4Vectors C API breaks on R 4.6.0, so the pin keeps the build stable.

## One file dominates the source tree

`R/enrichment.R` is the largest source file at about 58 KB. It is larger than the next two biggest files, `R/accessors.R` (~33 KB) and `R/commaData_constructor.R` (~25 KB), combined.
