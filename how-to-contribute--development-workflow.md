# Development workflow

commaKit uses a branch-and-PR workflow. `main` is the current known-good
development state, and every change (including typo, `.gitignore`, and
`.github/` changes) goes through a branch and pull request. Direct pushes or
merges to `main` are not allowed.

## Branches

Nontrivial work happens on a branch named `type/short-description`:

```text
test/      fix/       docs/      api/
feature/   refactor/  release/   pm/
```

Examples: `test/full-pipeline-integration`,
`fix/sliding-window-circular-boundary`, `api/mod-type-vector-consistency`,
`release/0.3.0`.

## Normal cycle

```bash
git status --short
git switch -c fix/short-description
# make one focused change
Rscript -e "devtools::test()"          # or a narrower filter
git status --short
git diff
git add R/diffMethyl.R tests/testthat/test-diffMethyl.R
git commit -m "Clear message explaining the why"
git push -u origin fix/short-description
gh pr create
```

## Commit discipline

One logical change per commit; the repository should work after every commit.
Ask "would I want to revert this independently?" If yes, it is a separate
commit.

- Stage specific files (`git add R/foo.R tests/testthat/test-foo.R`) rather than
  `git add .`.
- Keep formatting changes separate from behavior changes.
- Move generated files with their sources: `R/*.R` roxygen edits travel with
  `man/*.Rd`; `README.Rmd` travels with `README.md` and `man/figures/*`.
- Commit messages use an imperative summary plus one or two sentences on why.
  Include a closing keyword (`Closes #N`, `Fixes #N`, `Resolves #N`) when a
  commit fully implements a GitHub issue; a bare `(#N)` does not close it.

## Pull requests

Use the template in `.github/PULL_REQUEST_TEMPLATE.md`:

```markdown
## Summary
- What changed / Why it changed

## Test plan
- [ ] devtools::test()
- [ ] devtools::document() if roxygen changed
- [ ] devtools::check() if release-like or high-risk

## Risk
Low / Medium / High

## Notes for Carl
Scientific/domain assumptions or decisions needed.
```

## Releases

A release is a named stability point, distinct from a commit. It requires a
clean tree, passing `devtools::test()` and `devtools::check()`, an updated
`NEWS.md`, the correct `DESCRIPTION` version, and consistent README/vignettes.

Release flow: `release/x.y.z` -> PR -> `main` -> tag `vx.y.z` -> GitHub release.
The canonical current version is `0.2.0`; `.9000` suffixes mark active
development. See [Lore](lore) for the version history.

## Related

- [Testing](how-to-contribute--testing)
- [Tooling](how-to-contribute--tooling)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
