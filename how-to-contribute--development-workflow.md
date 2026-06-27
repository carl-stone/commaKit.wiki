# Development workflow

Every change to commaKit moves through a fixed cycle: branch, code, validate, document, style, open a PR, review, merge. No change reaches `main` outside this cycle, including typo fixes, `.gitignore` or `.Rbuildignore` edits, documentation, and `.github/` config changes.

## The cycle

1. **Branch.** Start from an up-to-date `main` and create a feature branch. Never commit directly to `main`.
2. **Code.** Make the smallest coherent change. One logical change per commit, and the repository should work after every commit.
3. **Validate.** Run the narrowest test command that proves the change. See [testing](how-to-contribute--testing) for the command set.
4. **Document.** If roxygen comments changed, run `Rscript -e "devtools::document()"` and commit the generated `man/*.Rd` files in the same commit as their source. If `README.Rmd` changed, rebuild and commit `README.md` and its figures together.
5. **Style.** Run `Rscript -e "styler::style_pkg()"` before committing. CI enforces the tidyverse style guide (2-space indentation, 80-character line width). See [tooling](how-to-contribute--tooling).
6. **PR.** Push the branch and open a pull request using the template below.
7. **Review.** Carl reviews for scientific and product judgment, not clerical diff inspection. The PR summary should state what changed, why it matters, what was tested, and any assumptions that need domain judgment.
8. **Merge.** After approval and green CI, the PR merges into `main`.

## Branching conventions

Nontrivial work happens on a branch. Branch names follow `type/short-description`:

| Type prefix | Use for |
|---|---|
| `test/` | test additions or reorganization |
| `fix/` | bug fixes |
| `docs/` | documentation and config |
| `api/` | exported function or argument changes |
| `feature/` | new functionality |
| `refactor/` | internal restructuring without behavior change |
| `release/` | release preparation |
| `pm/` | project-management changes |

Examples: `test/full-pipeline-integration`, `fix/sliding-window-circular-boundary`, `api/mod-type-vector-consistency`, `release/0.2.1`. The branch and release policy is defined in `dev/knowledge/branching-releases.md`.

## Commit discipline

A good commit answers what changed, why, which files belong together, and whether it can be reviewed without guessing. Stage files intentionally (`git add R/diffMethyl.R tests/testthat/test-diffMethyl.R`) rather than `git add -A`. Do not mix formatting with behavior changes; commit reformatting separately. Never commit secrets, local scratch, or agent state directories (`.codex/`, `.letta/`, `.lteams/`). The full policy lives in `dev/knowledge/git-discipline.md`.

## The closing-keyword rule

When a commit fully implements a GitHub issue, include a closing keyword so GitHub auto-closes the issue when the commit reaches `main`:

```text
Fix malformed CIGAR handling in Dorado parser.

Closes #231
```

Valid keywords are `Closes #N`, `Fixes #N`, and `Resolves #N`. A bare `(#N)` reference does not close the issue. Use a closing keyword only when the commit actually completes the issue.

## The PR template

Every meaningful change uses this template. It creates a checkpoint, CI history, a readable diff, and a record of decisions.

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

The template includes a "Closes" reminder so the PR states which issues it resolves. When work originates from commaBot, point the PR back to the Linear `commaKit Symphony` project.

## Release drafter and never weakening checks

`release-drafter.yaml` accumulates merged PR titles into a draft release note, so write PR titles as if they will appear in a changelog. A named release is a separate, deliberate step: it requires a clean tree, passing `devtools::test()` and `devtools::check()`, an updated `NEWS.md` and `DESCRIPTION` version, and a pushed tag (`release/x.y.z` -> PR -> `main` -> tag `vx.y.z`). Tags are reserved for real releases.

Do not weaken a check to make a PR pass. If a check is too broad or flaky, document the reason and narrow it deliberately rather than disabling it. See [tooling](how-to-contribute--tooling) for the workflow inventory and [deployment](deployment) for the release and pkgdown side.
