---
subject: "ci:powershell-param-position"
domain: "ci"
source: "IBuySpy-Shared/gh-devops-runners"
submitted: "2026-05-09T14:20:07Z"
type: "active-submission"
---

## Fact

In PowerShell scripts, param() must be the first executable statement. Only comments, #Requires, and using statements may precede it.

## Evidence

https://github.com/IBuySpy-Shared/gh-devops-runners/blob/main/scripts/image/check-vm-availability.ps1

## Does NOT apply to

<!-- Fill in before promoting: specific conditions where this pattern breaks down -->

## Scope check

- [ ] Applies broadly to this type of repo (not just one internal project)
- [ ] Free of product names, internal system names, org-specific tooling
- [ ] Has held true across ≥ 3 sprints or ≥ 2 similar incidents
- [ ] Another team would change their behavior based on this
