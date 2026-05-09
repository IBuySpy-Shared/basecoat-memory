---
subject: "ci:actionlint-sc2129-redirects"
category: "anti-pattern"
confidence: 0.95
created: "2026-05-09"
applies_to: "all teams"
---

# Actionlint Sc2129 Redirects

## Pattern

actionlint/shellcheck SC2129: multiple individual >> redirects in a GitHub Actions run: block are flagged as a style violation. Fix with grouped { cmd1; cmd2; } > file syntax.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — .github/workflows/findings-to-issues.yml, actionlint v1.7.12 SC2129

## Does NOT apply to

- Project-specific implementations that override this pattern