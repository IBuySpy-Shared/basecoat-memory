---
subject: "infra:azure-compute-gallery-naming"
domain: "infra"
source: "IBuySpy-Shared/gh-devops-runners"
submitted: "2026-05-09T14:20:24Z"
type: "active-submission"
---

## Fact

Azure Compute Gallery names accept only alphanumeric characters, underscores, and periods — no dashes. Strip hyphens from org names before constructing gallery names.

## Evidence

https://github.com/IBuySpy-Shared/gh-devops-runners/blob/main/infra/base/main.bicep

## Does NOT apply to

<!-- Fill in before promoting: specific conditions where this pattern breaks down -->

## Scope check

- [ ] Applies broadly to this type of repo (not just one internal project)
- [ ] Free of product names, internal system names, org-specific tooling
- [ ] Has held true across ≥ 3 sprints or ≥ 2 similar incidents
- [ ] Another team would change their behavior based on this
