---
subject: "ci:packer-temp-rg-isolation"
category: "anti-pattern"
confidence: 0.99
created: "2026-09-18"
applies_to: "Packer Azure image builds"
fact: "Give every Packer build a dedicated temporary resource group; never reuse a production resource group because build cleanup can delete its resources."
citations: "https://developer.hashicorp.com/packer/integrations/hashicorp/azure/latest/components/builder/arm"
---

# Packer temporary resource-group isolation

## Pattern

Set `build_resource_group_name` to a dedicated temporary resource group that is
isolated from production workloads.

## Evidence

- The Azure builder manages and cleans resources in its build resource group.
- Isolation prevents image-build cleanup from affecting production resources.

## Does NOT apply to

- Builds that let Packer create and own an isolated temporary resource group.
