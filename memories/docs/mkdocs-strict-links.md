---
subject: "docs:mkdocs-strict-links"
category: "convention"
confidence: 0.95
created: "2026-05-09"
applies_to: "all teams"
---

# Mkdocs Strict Links

## Pattern

MkDocs --strict mode fails when docs/ contain relative links outside the docs root (../scripts/, ../.github/). These warnings become errors. Remove --strict or fix all cross-tree links.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners deploy-docs.yml

## Does NOT apply to

- Project-specific implementations that override this pattern