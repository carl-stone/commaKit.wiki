# How to contribute

This section explains how work flows into commaKit, from picking up a task to a merged pull request. commaKit is an R/Bioconductor package (version 0.2.0, R >= 4.3.0, MIT) for bacterial DNA methylation analysis, built around the `commaData` S4 class. Read the repository-root `AGENTS.md` before any change, then the nearest directory `AGENTS.md` for every directory you touch.

## Where work comes from

Three surfaces matter, and they have distinct roles:

| Surface | Role |
|---|---|
| Linear project `commaKit Symphony` | Steward queue for Carl-facing work, milestones, decomposition, and worker dispatch. This is the primary task queue. |
| GitHub Issues (`carl-stone/commaKit`) | Public bug reports and external contributor work. Still tracked, but no longer the primary internal queue. |
| GitHub pull requests | The code integration surface. Every change lands through a PR. |

If a task is not tied to a Linear issue, GitHub issue, branch, or PR, say so explicitly in your final notes.

## Start-here checklist

Follow this before and during every change:

1. Run `git status --short --branch` before editing, so you know the branch and whether the tree already has changes.
2. Read the nearest `AGENTS.md` for every directory you touch.
3. Search before assuming. Use `rg` or `rg --files` to find source, tests, and docs rather than guessing.
4. Make the smallest coherent change that satisfies the request.
5. Run targeted validation and record the exact command and result.
6. Do not stage, revert, or overwrite unrelated user or agent changes.
7. All changes go through PRs. Never push or merge directly to `main`.
8. When a commit fully implements a GitHub issue, add a closing keyword (`Closes #N`, `Fixes #N`, or `Resolves #N`) to the commit message. A bare `(#N)` reference does not close the issue, so use it only when the work is complete.

## Definition of done

A change is done when all of the following hold:

- The smallest coherent change for the task is in place, and nothing unrelated was modified.
- Targeted validation passes, and the exact command and result are recorded in the PR body or worker report. See [testing](how-to-contribute--testing).
- Roxygen sources and their generated `man/*.Rd` files were regenerated together when documentation changed, and generated README outputs match `README.Rmd`.
- Code is formatted with `styler` and passes `lintr`. See [tooling](how-to-contribute--tooling).
- CI checks pass without being weakened.
- The change is on a branch with an open PR that uses the PR template, and any issue it fully implements is referenced with a closing keyword.

## Pages in this section

- [Development workflow](how-to-contribute--development-workflow): the branch to merge cycle, branching and release conventions, and the PR template.
- [Testing](how-to-contribute--testing): the testthat suite, validation commands, and what behaviors the suite enforces.
- [Debugging](how-to-contribute--debugging): common errors, known traps, and the opt-in error-tracking layer.
- [Tooling](how-to-contribute--tooling): the build and check toolchain, pre-commit hooks, the devcontainer, and the GitHub Actions workflows.
- [Patterns and conventions](how-to-contribute--patterns-and-conventions): coding patterns, naming rules, and core contracts to preserve.
