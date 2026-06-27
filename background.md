# Background

Active contributors: Carl Stone

This section records the reasoning and history behind commaKit's current shape. It explains why the package behaves the way it does, which behaviors trip people up, and how the data model and package identity arrived at their present form. Use it when a design choice looks surprising and you want the rationale before changing it.

commaKit is version 0.2.0, an R package (R >= 4.3.0, MIT license, repository `carl-stone/commaKit`) for genome-wide bacterial DNA methylation analysis. Its central object, `commaData`, extends `RangedSummarizedExperiment`. The durable source for this background material is the knowledge bundle under `dev/knowledge/`, especially `dev/knowledge/design-decisions.md`, `dev/knowledge/known-issues.md`, and `dev/knowledge/branching-releases.md`.

## Sub-pages

| Page | What it covers | Primary source |
|---|---|---|
| [Design decisions](background--design-decisions) | The 14 architecture and API decisions (D-001 .. D-014) that explain current behavior. | `dev/knowledge/design-decisions.md` |
| [Pitfalls and danger zones](background--pitfalls) | Verified-safe potential bugs, known gotchas, edge cases, and known limitations. | `dev/knowledge/known-issues.md` |
| [Migration context](background--migration-context) | The Schema v2 data-model migration and the `comma` to `commaKit` rename. | `NEWS.md`, `dev/knowledge/design-decisions.md` |

## Related pages

- [Primitives](primitives)
- [Features](features)
- [Deployment](deployment)
