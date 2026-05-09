---
subject: "ci:required-status-check-names"
domain: "ci"
source: "IBuySpy-Shared/gh-devops-runners"
submitted: "2026-05-09T14:20:09Z"
type: "active-submission"
---

## Fact

GitHub branch protection required status check contexts must match the workflow job 'name:' property, not the job key. Mismatches cause checks that never satisfy the gate.

## Evidence

https://github.com/IBuySpy-Shared/gh-devops-runners/blob/main/.github/workflows/security-infra.yml

## Does NOT apply to

<!-- Fill in before promoting: specific conditions where this pattern breaks down -->

## Scope check

- [ ] Applies broadly to this type of repo (not just one internal project)
- [ ] Free of product names, internal system names, org-specific tooling
- [ ] Has held true across ≥ 3 sprints or ≥ 2 similar incidents
- [ ] Another team would change their behavior based on this
