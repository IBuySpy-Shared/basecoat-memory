---
subject: "infra:azure-compute-gallery-naming"
category: "convention"
confidence: 0.99
created: "2026-05-09"
applies_to: "all teams"
---

# Azure Compute Gallery Naming

## Pattern

Azure Compute Gallery names accept only alphanumeric characters, underscores, and periods — NO dashes. Strip hyphens from org names before constructing gallery names.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — infra/base/main.bicep:141 (var orgClean = replace(org, '-', '')), Azure deployment error

## Does NOT apply to

- Project-specific implementations that override this pattern