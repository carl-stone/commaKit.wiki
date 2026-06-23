# Development workflow

The development cycle is: branch, code, test, PR, review, merge. The goal is trust, not bureaucracy: every commit should tell a coherent story and leave the repository in a working state.

## Branch policy

### main

`main` is the current known-good development state. It does not mean perfect, but it means no half-finished refactors, no mystery piles of uncommitted work, and no knowingly broken examples or tests.

### Feature branches

Nontrivial work happens on a branch. Use branches for:

- Exported function changes
- S4 class changes
- Statistical behavior changes
- Parser changes
- Plot semantics changes
- Test additions across multiple files
- Vignette rewrites
- Release preparation
- Anything where rollback might matter

### Branch naming format

```text
type/short-description
```

Allowed types:

```text
test/
fix/
docs/
api/
feature/
refactor/
release/
pm/
```

Examples:

```text
test/full-pipeline-integration
docs/data-import-troubleshooting
fix/sliding-window-circular-boundary
api/mod-type-vector-consistency
release/0.1.0
```

### Direct-to-main exceptions

Small, low-risk changes may go directly to `main`:

- Typo fixes
- Small `.gitignore` / `.Rbuildignore` changes
- Small planning or documentation updates
- GitHub Issues updates
- Focused project-management docs

When in doubt, branch.

## Commit discipline

### One logical change per commit

Good commit boundaries: one bug fix, one documentation update, one test reorganization, one feature.

Bad commit boundaries: "stuff", "updates", README changes plus statistical model changes plus unrelated test renames.

### Stage intentionally

Prefer staging specific files:

```bash
git add R/diffMethyl.R tests/testthat/test-diffMethyl.R
```

Avoid casual broad staging (`git add .`, `git add -A`) unless you have carefully reviewed every file.

### Commit messages

```text
Short imperative summary.

One or two sentences explaining why this change exists and what problem it solves.
```

### Generated files move with their sources

- Roxygen edits in `R/*.R` must commit generated `man/*.Rd` changes in the same commit.
- `README.Rmd` edits must commit generated `README.md` and `man/figures/*` changes in the same commit.
- Do not commit generated files without the source that generated them.

### Do not mix formatting with behavior

If reformatting many files, commit that separately from logic changes. Formatting diffs hide real code changes and make `git blame` harder.

## Standard workflow

### Normal feature or fix

```bash
git status --short
git switch -c test/full-pipeline-integration
# make changes
Rscript -e "devtools::test()"
git status --short
git diff
git add specific-files
git commit -m "Clear message explaining the change"
git push -u origin test/full-pipeline-integration
gh pr create
```

### Small direct-to-main fix

```bash
git status --short
# edit one or two files
git diff
git add specific-file
git commit -m "Clear message"
git push
```

### Release workflow

```bash
git switch main
git pull
git switch -c release/0.1.0
# update DESCRIPTION, NEWS, docs
Rscript -e "devtools::test()"
Rscript -e "devtools::check()"
git commit
git push -u origin release/0.1.0
gh pr create
# after merge
git tag v0.1.0
git push origin v0.1.0
```

Release flow: `release/x.y.z` -> PR -> `main` -> tag `vx.y.z` -> GitHub release.

## Validation before committing

| Change type | Command |
|---|---|
| R code | `Rscript -e "devtools::test()"` |
| Roxygen edits | `Rscript -e "devtools::document()"` |
| README edits | `Rscript -e "devtools::build_readme()"` |
| PR or release | `Rscript -e "devtools::check()"` |

If tests are not run, say so explicitly in the final summary.

## Key source files

| File | Purpose |
|---|---|
| `dev/knowledge/git-discipline.md` | Commit, staging, review, and validation expectations |
| `dev/knowledge/branching-releases.md` | Branch, PR, version, release, and tag policy |
| `.github/workflows/R-CMD-check.yaml` | CI check workflow |

## See also

- [Contributing](how-to-contribute) -- work pickup and review expectations
- [Testing](how-to-contribute--testing) -- test framework and conventions
- [Tooling](how-to-contribute--tooling) -- CI and build system
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) -- coding style
