---
subject: "infra:avm-vm-run-commands"
category: "convention"
confidence: 0.92
created: "2026-05-09"
applies_to: "all teams"
---

# Avm Vm Run Commands

## Pattern

AVM Virtual Machine module (br/public:avm/res/compute/virtual-machine) does not support runCommands or RunCommandWindows VM extensions. Use an 'existing' resource reference pattern for these extensions.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — infra/base/main.bicep ghVmExisting resource pattern, PR #237

## Does NOT apply to

- Project-specific implementations that override this pattern