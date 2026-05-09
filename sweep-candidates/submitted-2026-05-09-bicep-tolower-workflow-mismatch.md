---
subject: "infra:bicep-tolower-workflow-mismatch"
domain: "infra"
source: "IBuySpy-Shared/gh-devops-runners"
submitted: "2026-05-09T14:20:21Z"
type: "active-submission"
---

## Fact

Workflow bash steps referencing Bicep-named resources must lowercase values to match Bicep's toLower(). Mixed-case values cause resource-not-found failures at deploy time.

## Evidence

https://github.com/IBuySpy-Shared/gh-devops-runners/blob/main/.github/workflows/deploy-base.yml

## Does NOT apply to

<!-- Fill in before promoting: specific conditions where this pattern breaks down -->

## Scope check

- [ ] Applies broadly to this type of repo (not just one internal project)
- [ ] Free of product names, internal system names, org-specific tooling
- [ ] Has held true across ≥ 3 sprints or ≥ 2 similar incidents
- [ ] Another team would change their behavior based on this
