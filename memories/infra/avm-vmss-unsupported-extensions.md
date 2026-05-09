---
subject: "infra:avm-vmss-unsupported-extensions"
category: "convention"
confidence: 0.9
created: "2026-05-09"
applies_to: "all teams"
---

# Avm Vmss Unsupported Extensions

## Pattern

AVM VMSS module (br/public:avm/res/compute/virtual-machine-scale-set) does not support diskControllerType, GuestConfiguration, or MDE extensions. Declare these as hand-rolled resources with explicit dependsOn.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — infra/base/main.bicep:548-667, PR #237

## Does NOT apply to

- Project-specific implementations that override this pattern