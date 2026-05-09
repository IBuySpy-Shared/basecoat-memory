---
subject: "ci:org-rulesets-api"
category: "convention"
confidence: 0.97
created: "2026-05-09"
applies_to: "all teams"
---

# Org Rulesets Api

## Pattern

GitHub org rulesets can be fully managed via 'gh api --method POST /orgs/{org}/rulesets' with admin:org scope — no UI needed. Scoping require-signed-commits to ~ALL branches blocks feature branch pushes; use ~DEFAULT_BRANCH.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — session 2026-05-09, issue #373, rulesets 16177273 and 16177279

## Does NOT apply to

- Project-specific implementations that override this pattern