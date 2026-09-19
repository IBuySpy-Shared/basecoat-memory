---
subject: "ci:powershell-param-position"
category: "convention"
confidence: 0.98
created: "2026-09-18"
applies_to: "PowerShell script files"
fact: "Place param() before executable statements in a PowerShell script; only comments, #Requires, and using statements may precede it."
citations: "https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_functions_advanced_parameters"
---

# PowerShell parameter block position

## Pattern

Place `param()` before executable statements in a PowerShell script. Put
`Set-StrictMode`, preference assignments, and other executable setup after it.

## Evidence

- Defined by PowerShell's script parameter parsing behavior.
- Reproduced consistently when scripts are parsed locally and in CI.

## Does NOT apply to

- Function bodies, where attributes may precede the function's `param()` block.
