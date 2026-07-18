# How to contribute

This section covers how to work in the commaKit codebase: the development
workflow, testing, debugging, coding patterns, and tooling. It reflects the
conventions in the repository's `AGENTS.md` files and the `dev/knowledge/`
bundle.

## Work pickup

Internal commaKit work is tracked in the Linear project `commaKit Symphony`.
GitHub Issues remain the public bug and external-contributor tracker. Before
editing, run `git status --short --branch` and identify whether the work is tied
to a Linear issue, GitHub issue, branch, or PR.

## The short version

1. Branch from `main` (`type/short-description`, for example
   `fix/sliding-window-circular-boundary`). All changes go through a PR; never
   push or merge directly to `main`.
2. Make the smallest coherent change that satisfies the request. Read the
   nearest `AGENTS.md` for every directory you touch.
3. Run the narrowest validation that proves the change, then broaden as needed.
4. Format with `styler::style_pkg()` and regenerate docs with
   `devtools::document()` when roxygen changes.
5. Open a PR using the template, stating what changed, why, the test plan, and
   the risk level. Include a closing keyword (`Closes #N`) when a commit fully
   implements a GitHub issue.

## Definition of done

- The change is focused and the repository works after it.
- Targeted tests pass, and the exact command/result is recorded.
- Generated files (`man/*.Rd`, `README.md`, README figures) move with their
  sources.
- No secrets, local agent state (`.codex/`, `.letta/`), or unrelated files are
  committed.
- Durable facts that changed are reflected in the relevant `dev/knowledge/`
  card in the same change.

## In this section

- [Development workflow](how-to-contribute--development-workflow) - branch, code, test, PR, merge.
- [Testing](how-to-contribute--testing) - frameworks, fixtures, and how to run tests.
- [Debugging](how-to-contribute--debugging) - environment pitfalls and troubleshooting.
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) - coding style and the
  contracts that must hold.
- [Tooling](how-to-contribute--tooling) - build system, linters, pre-commit, and CI.
