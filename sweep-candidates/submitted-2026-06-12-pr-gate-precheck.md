---
subject: "ci:pr-gate-precheck"
domain: "ci"
source: "IBuySpy-Dev/wawkr"
submitted: "2026-06-12T05:52:08Z"
type: "active-submission"
team: "WawkR"
---

## Fact

Fail-fast PR checks for required release labels and PRD/spec links should run pre-push locally or in a lightweight preflight job to prevent expensive full-pipeline failures.

## Evidence

https://github.com/IBuySpy-Shared/basecoat/actions/runs/27375142260

## Does NOT apply to

<!-- Fill in before promoting: specific conditions where this pattern breaks down -->

## Scope check

- [ ] Applies broadly to this type of repo (not just one internal project)
- [ ] Free of product names, internal system names, org-specific tooling
- [ ] Has held true across ≥ 3 sprints or ≥ 2 similar incidents
- [ ] Another team would change their behavior based on this
