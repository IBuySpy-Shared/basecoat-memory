---
subject: "infra:gallery-image-def-immutable"
domain: "infra"
source: "IBuySpy-Shared/gh-devops-runners"
submitted: "2026-05-09T14:20:28Z"
type: "active-submission"
---

## Fact

Azure Compute Gallery image definition properties (e.g. IsAcceleratedNetworkSupported) are immutable after creation. Adding or changing feature flags on existing defs causes PropertyChangeNotAllowed errors.

## Evidence

https://github.com/IBuySpy-Shared/gh-devops-runners/blob/main/infra/images/main.bicep

## Does NOT apply to

<!-- Fill in before promoting: specific conditions where this pattern breaks down -->

## Scope check

- [ ] Applies broadly to this type of repo (not just one internal project)
- [ ] Free of product names, internal system names, org-specific tooling
- [ ] Has held true across ≥ 3 sprints or ≥ 2 similar incidents
- [ ] Another team would change their behavior based on this
