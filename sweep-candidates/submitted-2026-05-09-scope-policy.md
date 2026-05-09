---
subject: "memory:scope-policy"
domain: "memory"
source: "IBuySpy-Shared/basecoat"
submitted: "2026-05-09T13:47:38Z"
type: "active-submission"
---

## Fact

Before store_memory, validate: repo-scoped (not project-specific), generic (useful to any BaseCoat team), durable (true in 3+ sprints), actionable (changes agent behavior). All four must be yes.

## Evidence

https://github.com/IBuySpy-Shared/basecoat/issues/618

## Does NOT apply to

<!-- Fill in before promoting: specific conditions where this pattern breaks down -->

## Scope check

- [ ] Applies broadly to this type of repo (not just one internal project)
- [ ] Free of product names, internal system names, org-specific tooling
- [ ] Has held true across ≥ 3 sprints or ≥ 2 similar incidents
- [ ] Another team would change their behavior based on this
