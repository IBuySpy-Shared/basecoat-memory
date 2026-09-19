---
subject: "ci:powershell-colon-interpolation"
category: "anti-pattern"
confidence: 0.98
created: "2026-09-18"
applies_to: "PowerShell expandable strings"
fact: "When a variable is followed by a colon in an expandable PowerShell string, delimit its name as ${var}:text to avoid scope or drive parsing."
citations: "https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_quoting_rules"
---

# PowerShell colon interpolation

## Pattern

Use `"${name}:value"` rather than `"$name:value"` when a colon immediately
follows a variable name in an expandable string.

## Evidence

- Defined by PowerShell's variable and scope parsing rules.
- Reproduced consistently in local scripts and CI shell steps.

## Does NOT apply to

- Single-quoted strings, which do not expand variables.
