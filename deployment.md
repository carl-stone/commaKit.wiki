# Deployment

Active contributors: Carl Stone

commaKit is an R library, not a running service, so "deployment" means the release and documentation pipeline: how a stable version is named and tagged, how release notes are drafted, how the documentation site is built and published, how users install the package, and the path toward Bioconductor submission. The branch, PR, version, release, and tag policy is defined in `dev/knowledge/branching-releases.md`.

## Release process

A release is a named stability point, distinct from an ordinary commit. The policy in `dev/knowledge/branching-releases.md` requires all of the following before a release:

- clean git status
- `devtools::test()` passes
- `devtools::check()` passes, or any deviation is explicitly accepted
- `NEWS.md` updated
- `DESCRIPTION` version correct
- README and vignettes consistent with the version
- a release tag pushed

Release preparation happens on a dedicated branch (`release/x.y.z`). On a release branch only version bumps, `NEWS.md` updates, documentation fixes, test and check fixes, and R CMD check / BiocCheck fixes are allowed; new features, API redesigns, and unrelated refactors are not. The flow is `release/x.y.z` -> PR -> `main` -> tag `vx.y.z` -> GitHub release. Tags are reserved for real releases and are never applied to ordinary development commits.

The canonical current version is `0.2.0`. The version ladder runs `0.2.x` for patches, `0.3.0` for the next internal feature milestone, `0.99.0` as the Bioconductor submission version, and `1.0.0` only after real external stability. The `.9000` suffix marks active development after a checkpoint.

## Release drafter

Release notes are drafted automatically. The `.github/workflows/release-drafter.yaml` workflow runs the `release-drafter/release-drafter@v6` action on every push to `main` (and on manual `workflow_dispatch`), using the configuration in `.github/release-drafter.yml`. It maintains a draft GitHub release that accumulates merged pull requests, so by the time a version is tagged the release notes are already assembled and can be reconciled with the hand-written `NEWS.md`.

## Documentation site (pkgdown)

The user-facing documentation site is built with pkgdown and published at https://carl-stone.github.io/commaKit/. The `_pkgdown.yml` configuration sets that URL, the Bootstrap 5 template, and the `docs/_site` build destination.

The `.github/workflows/pkgdown.yaml` workflow builds and deploys the site. It runs on pushes to `main`/`master`, on pull requests, on published releases, and on manual dispatch, inside the `bioconductor/bioconductor_docker:RELEASE_3_22` container. It installs pkgdown and the local package, runs `pkgdown::build_site()`, writes a `.nojekyll` marker, and on non-PR events deploys the built site to the `gh-pages` branch via the GitHub Pages deploy action. Pull request runs build the site to verify it compiles but do not deploy.

## Installation

Users install the development package directly from GitHub:

```r
devtools::install_github("carl-stone/commaKit")
```

This requires the package's R dependencies; statistical and annotation backends such as `methylKit`, `limma`, `clusterProfiler`, `Rsamtools`, `rtracklayer`, and `BSgenome` are `Suggests` and are only needed for the paths that use them.

## Path to Bioconductor

The longer-term target is a Bioconductor submission. That requires passing the `BiocCheck` gate in addition to `R CMD check`, and bumping the version to the `0.99.0` Bioconductor submission number per the version policy. Until then the package is distributed from GitHub and validated with `devtools::check()` and `BiocCheck` locally and in CI. The tooling that runs these checks is described in [tooling](how-to-contribute--tooling), and the day-to-day branch and PR flow is in [development workflow](how-to-contribute--development-workflow).

## Related pages

- [Tooling](how-to-contribute--tooling)
- [Development workflow](how-to-contribute--development-workflow)
- [Background](background)
