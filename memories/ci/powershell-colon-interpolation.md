---
subject: "ci:powershell-colon-interpolation"
category: "anti-pattern"
confidence: 0.95
created: "2026-05-09"
applies_to: "all teams"
---

# Powershell Colon Interpolation

## Pattern

In PowerShell double-quoted strings, '$var:text' is parsed as a drive-path reference (like $env:PATH). Use '${var}' braces when a colon follows a variable name in string interpolation.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — scripts/identity/setup-github-oidc.ps1:92, PR fix for broken federated credential subject

## Does NOT apply to

- Project-specific implementations that override this pattern