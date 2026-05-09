---
subject: "ci:actionlint-heredoc-tables"
category: "convention"
confidence: 0.95
created: "2026-05-09"
applies_to: "all teams"
---

# Actionlint Heredoc Tables

## Pattern

actionlint treats lines starting with | in run: heredocs as YAML block scalars, causing syntax-check failures. Replace markdown tables in run: blocks with printf statements.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners findings-to-issues.yml

## Does NOT apply to

- Project-specific implementations that override this pattern