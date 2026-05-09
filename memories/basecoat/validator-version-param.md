---
subject: "basecoat:validator-version-param"
category: "convention"
confidence: 0.92
created: "2026-05-09"
applies_to: "all teams"
---

# Validator Version Param

## Pattern

validate-basecoat-sync.ps1 has a hardcoded ExpectedVersion param default that must be manually updated after each Basecoat version upgrade — it does not auto-detect the synced version.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners scripts/basecoat/validate-basecoat-sync.ps1

## Does NOT apply to

- Project-specific implementations that override this pattern