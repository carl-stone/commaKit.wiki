# Contributing

commaKit is developed by Carl Stone with assistance from AI agents (commaBot). Contributions follow a branch-and-PR workflow with one logical change per commit. This section covers how to pick up work, submit changes, and meet review expectations.

## How work is tracked

- **Linear project `commaKit Symphony`** is the primary task queue for Carl-facing work, milestones, and worker dispatch.
- **GitHub PRs** are the code integration surface.
- **GitHub Issues** may document public bugs or external contributor work, but are no longer the primary task queue.
- **`dev/knowledge/`** holds durable project knowledge in an OKF-style bundle.

## Picking up work

1. Run `git status --short --branch` before starting.
2. Identify whether the work is tied to a Linear issue, GitHub issue, branch, or PR. If none is provided, note that in your final summary.
3. Read the nearest `AGENTS.md` for every directory you touch.
4. Search before assuming: use `rg` or `rg --files` for source, tests, and docs.
5. Make the smallest coherent change that satisfies the request.
6. Run targeted validation and record the exact command and result.

## Pull request expectations

Every meaningful code, test, API, or docs change should have a PR, even if Carl is the only human reviewer. A PR creates a checkpoint, CI history, a readable diff, and a place to discuss decisions.

### Required PR template

```markdown
## Summary
- What changed
- Why it changed

## Test plan
- [ ] devtools::test()
- [ ] devtools::document() if roxygen changed
- [ ] devtools::check() if release-like or high-risk

## Risk
Low / Medium / High

What could break?

## Notes for Carl
Scientific/domain assumptions, decisions needed, or anything that needs product-owner judgment.
```

## Review expectations

Carl's review role is product and science judgment, not clerical diff inspection. The agent or contributor should summarize what changed, why it matters, what was tested, and what assumptions need Carl's domain judgment.

## Key rules

- Do not stage, revert, or overwrite unrelated user or agent changes.
- Do not commit secrets, tokens, local paths, or machine-specific caches.
- Do not hand-edit generated `man/*.Rd` files. Run `devtools::document()` instead.
- Keep local agent state directories (`.codex/`, `.letta/`, `.lteams/`) out of the repo.
- Generated files (Rd, README.md, figures) must move with their sources in the same commit.

## Pages in this section

- [Development workflow](how-to-contribute--development-workflow) -- branch, code, test, PR, merge cycle
- [Testing](how-to-contribute--testing) -- testthat edition 3, fixtures, and conventions
- [Debugging](how-to-contribute--debugging) -- common errors and gotchas
- [Tooling](how-to-contribute--tooling) -- devtools, roxygen2, lintr, styler, pre-commit hooks, renv, CI
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) -- coding style and API conventions

## See also

- [Git discipline](../../dev/knowledge/git-discipline.md) -- commit, staging, and validation expectations
- [Branching and releases](../../dev/knowledge/branching-releases.md) -- branch, PR, version, and tag policy
- [Getting started](overview--getting-started) -- installation and first analysis
