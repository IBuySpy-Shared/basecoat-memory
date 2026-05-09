---
subject: "ci:org-ruleset-scope"
category: "convention"
confidence: 0.97
created: "2026-05-09"
applies_to: "all teams"
---

# Org Ruleset Scope

## Pattern

Org ruleset require-signed-commits scoped to ~ALL blocks unsigned Copilot feature branch pushes. Fix: scope to ~DEFAULT_BRANCH via PUT /orgs/{org}/rulesets/{id}.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners PR #390, ruleset ID 16177279

## Does NOT apply to

- Project-specific implementations that override this pattern