---
subject: "security:findings-to-issues"
domain: "security"
source: "IBuySpy-Shared/gh-devops-runners"
submitted: "2026-05-09T19:11:39Z"
type: "active-submission"
---

## Fact

Security tool findings (Trivy CVEs, CodeQL alerts) only persist in CI logs by default. Add a workflow_run-triggered findings-to-issues workflow that downloads scan artifacts and deduplicates labeled GitHub Issues for HIGH/CRITICAL findings.

## Evidence

https://github.com/IBuySpy-Shared/gh-devops-runners/pull/390

## Does NOT apply to

<!-- Fill in before promoting: specific conditions where this pattern breaks down -->

## Scope check

- [ ] Applies broadly to this type of repo (not just one internal project)
- [ ] Free of product names, internal system names, org-specific tooling
- [ ] Has held true across ≥ 3 sprints or ≥ 2 similar incidents
- [ ] Another team would change their behavior based on this
