# assistant-blueprint-registry

Curated registry of **blueprints** — production-grade design docs proposing new features, integrations, or architectural changes — for the [Assistant](https://github.com/Eudritch/Assistant) note-taking app.

## Status

**Bootstrap.** Phased delivery defined in the host repo at `docs/production-plan/05-marketplace-blueprints-quality/blueprints/`:

- **P0:** spec + governance docs (this repo's purpose).
- **P1:** local blueprint store inside the app.
- **P2:** online registry (this repo becomes the canonical source).
- **P3:** in-app governance UI.
- **P4:** blueprint → pack transpiler.

## What is a blueprint?

A blueprint is a markdown document with structured frontmatter that describes a proposed addition to the Assistant ecosystem (a feature, a workflow, an integration, a shared convention). Blueprints are reviewed by Maintainers and either accepted (becoming canonical references for pack authors), declined (visible only to author + Maintainers), or returned for revision.

## Layout (planned)

```
blueprints/<status>/<id>-<slug>.md   # accepted / proposed / declined
schema/blueprint.schema.json
CODEOWNERS                            # Steward + Maintainers
```

## Governance

- **Steward:** TBD — appointed before GA.
- **Maintainers:** ≥3, TBD — appointed before GA.
- **License:** CC-BY-4.0 (blueprints are documents, not code).
