---
subject: "ci:powershell-colon-interpolation"
domain: "ci"
source: "IBuySpy-Shared/gh-devops-runners"
submitted: "2026-05-09T14:20:11Z"
type: "active-submission"
---

## Fact

In PowerShell double-quoted strings, ':text' is parsed as a drive-path reference (like :PATH). Use '' braces when a colon follows a variable name.

## Evidence

https://github.com/IBuySpy-Shared/gh-devops-runners/blob/main/scripts/identity/setup-github-oidc.ps1

## Does NOT apply to

<!-- Fill in before promoting: specific conditions where this pattern breaks down -->

## Scope check

- [ ] Applies broadly to this type of repo (not just one internal project)
- [ ] Free of product names, internal system names, org-specific tooling
- [ ] Has held true across ≥ 3 sprints or ≥ 2 similar incidents
- [ ] Another team would change their behavior based on this
