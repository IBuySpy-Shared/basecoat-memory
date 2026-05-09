---
subject: "ci:actionlint-heredoc-yaml-tables"
category: "anti-pattern"
confidence: 0.97
created: "2026-05-09"
applies_to: "all teams"
---

# Actionlint Heredoc Yaml Tables

## Pattern

actionlint parses lines starting with '|' inside run: heredocs as YAML block scalars, causing syntax-check failures. Replace markdown tables in heredocs with printf or echo statements.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — .github/workflows/findings-to-issues.yml:95, actionlint [syntax-check]

## Does NOT apply to

- Project-specific implementations that override this pattern