---
subject: "ci:required-status-check-names"
category: "convention"
confidence: 0.97
created: "2026-05-09"
applies_to: "all teams"
---

# Required Status Check Names

## Pattern

GitHub branch protection required status check contexts must match the workflow job 'name:' property, not the job key. E.g. use 'Bicep Build Validation' not 'bicep-lint'.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — .github/workflows/security-infra.yml, GitHub API branch protection setup

## Does NOT apply to

- Project-specific implementations that override this pattern