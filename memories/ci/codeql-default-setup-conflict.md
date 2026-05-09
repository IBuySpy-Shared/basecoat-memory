---
subject: "ci:codeql-default-setup-conflict"
category: "anti-pattern"
confidence: 0.97
created: "2026-05-09"
applies_to: "all teams"
---

# Codeql Default Setup Conflict

## Pattern

CodeQL default setup must be disabled when using an advanced workflow config (codeql.yml). Leaving both enabled causes 'cannot be processed when the default setup is enabled' errors.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — CodeQL job log run 24537688186

## Does NOT apply to

- Project-specific implementations that override this pattern