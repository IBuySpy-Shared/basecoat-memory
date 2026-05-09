---
subject: "ci:packer-temp-rg-isolation"
domain: "ci"
source: "IBuySpy-Shared/gh-devops-runners"
submitted: "2026-05-09T14:20:16Z"
type: "active-submission"
---

## Fact

Packer's build_resource_group_name must never equal the production resource group. Packer cleanup deletes ALL resources in that RG, destroying production infra if shared.

## Evidence

https://github.com/IBuySpy-Shared/gh-devops-runners/blob/main/.github/workflows/build-linux-image.yml

## Does NOT apply to

<!-- Fill in before promoting: specific conditions where this pattern breaks down -->

## Scope check

- [ ] Applies broadly to this type of repo (not just one internal project)
- [ ] Free of product names, internal system names, org-specific tooling
- [ ] Has held true across ≥ 3 sprints or ≥ 2 similar incidents
- [ ] Another team would change their behavior based on this
