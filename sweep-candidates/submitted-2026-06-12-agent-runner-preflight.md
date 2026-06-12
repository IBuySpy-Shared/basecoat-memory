---
subject: "ci:agent-runner-preflight"
domain: "ci"
source: "IBuySpy-Dev/wawkr"
submitted: "2026-06-12T05:51:58Z"
type: "active-submission"
team: "WawkR"
---

## Fact

When multiple agent workflows fail at the same execution step, treat it as shared runner/runtime drift and run a single preflight health gate before dispatching specialized agents.

## Evidence

https://github.com/IBuySpy-Shared/basecoat/actions/runs/27251063924

## Does NOT apply to

<!-- Fill in before promoting: specific conditions where this pattern breaks down -->

## Scope check

- [ ] Applies broadly to this type of repo (not just one internal project)
- [ ] Free of product names, internal system names, org-specific tooling
- [ ] Has held true across ≥ 3 sprints or ≥ 2 similar incidents
- [ ] Another team would change their behavior based on this
