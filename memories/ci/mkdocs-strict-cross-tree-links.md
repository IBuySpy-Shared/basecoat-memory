---
subject: "ci:mkdocs-strict-cross-tree-links"
category: "anti-pattern"
confidence: 0.95
created: "2026-05-09"
applies_to: "all teams"
---

# Mkdocs Strict Cross Tree Links

## Pattern

MkDocs --strict converts all link warnings to errors. Docs that reference files outside docs/ (e.g. ../scripts/ or ../.github/) will abort the build. Remove --strict or set 'validation: links: not_found: warn' in mkdocs.yml.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — .github/workflows/deploy-docs.yml, 34 link warnings in RUNNER_SECURITY_BASELINE.md and TELEMETRY_ADOPTION.md

## Does NOT apply to

- Project-specific implementations that override this pattern