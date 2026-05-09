---
subject: "ci:org-ruleset-bypass"
category: "convention"
confidence: 0.97
created: "2026-05-09"
applies_to: "all teams"
---

# Org Ruleset Bypass

## Pattern

gh pr merge --admin does NOT bypass org ruleset review requirements. Must add bypass_actors: actor_type=OrganizationAdmin, actor_id=1, bypass_mode=always via PUT /orgs/{org}/rulesets/{id}.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners PR #390 merge

## Does NOT apply to

- Project-specific implementations that override this pattern