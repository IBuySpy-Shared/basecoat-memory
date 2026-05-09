---
subject: "ci:packer-temp-rg-isolation"
category: "anti-pattern"
confidence: 0.99
created: "2026-05-09"
applies_to: "all teams"
---

# Packer Temp Rg Isolation

## Pattern

Packer's build_resource_group_name must never equal the production RESOURCE_GROUP. Packer cleanup deletes ALL resources in that RG, destroying production infra if shared.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — Incident 2026-04-17, PR #118, issue #119

## Does NOT apply to

- Project-specific implementations that override this pattern