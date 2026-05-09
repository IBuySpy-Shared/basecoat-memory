---
subject: "infra:bicep-tolower-workflow-mismatch"
category: "anti-pattern"
confidence: 0.95
created: "2026-05-09"
applies_to: "all teams"
---

# Bicep Tolower Workflow Mismatch

## Pattern

Workflow bash steps that reference Bicep-named resources must lowercase values with 'tr' (or equivalent) to match Bicep's toLower(). Mixed-case org names cause name mismatch failures.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — .github/workflows/deploy-base.yml:67, PR #221, run 24746001881

## Does NOT apply to

- Project-specific implementations that override this pattern