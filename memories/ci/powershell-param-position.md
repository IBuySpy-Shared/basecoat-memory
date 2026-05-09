---
subject: "ci:powershell-param-position"
category: "convention"
confidence: 0.98
created: "2026-05-09"
applies_to: "all teams"
---

# Powershell Param Position

## Pattern

In PowerShell scripts, param() must be the FIRST executable statement. Only comments, #Requires, and using statements may precede it. Set-StrictMode and $ErrorActionPreference must come AFTER param().

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — scripts/image/check-vm-availability.ps1:25-44, GitHub Actions run 24546069456

## Does NOT apply to

- Project-specific implementations that override this pattern