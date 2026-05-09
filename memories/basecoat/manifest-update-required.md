---
subject: "basecoat:manifest-update-required"
category: "convention"
confidence: 0.97
created: "2026-05-09"
applies_to: "all teams"
---

# Manifest Update Required

## Pattern

Verify Agent Manifest CI check fails after Basecoat upgrade when new agents or skills are added. Always run scripts/manifest/update-agent-manifest.ps1 after every sync before pushing.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners manifest-guard.yml

## Does NOT apply to

- Project-specific implementations that override this pattern