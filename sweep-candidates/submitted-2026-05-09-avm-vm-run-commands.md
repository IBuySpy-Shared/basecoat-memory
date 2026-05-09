---
subject: "infra:avm-vm-run-commands"
domain: "infra"
source: "IBuySpy-Shared/gh-devops-runners"
submitted: "2026-05-09T14:20:23Z"
type: "active-submission"
---

## Fact

AVM Virtual Machine module (br/public:avm/res/compute/virtual-machine) does not support runCommands or RunCommandWindows VM extensions. Use an existing resource reference for these.

## Evidence

https://github.com/IBuySpy-Shared/gh-devops-runners/blob/main/infra/base/main.bicep

## Does NOT apply to

<!-- Fill in before promoting: specific conditions where this pattern breaks down -->

## Scope check

- [ ] Applies broadly to this type of repo (not just one internal project)
- [ ] Free of product names, internal system names, org-specific tooling
- [ ] Has held true across ≥ 3 sprints or ≥ 2 similar incidents
- [ ] Another team would change their behavior based on this
