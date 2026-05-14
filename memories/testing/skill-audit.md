---
subject: "testing:skill-audit"
category: "testing"
confidence: 0.9
created: "2026-05-14"
applies_to: "all teams"
---

# Skill Audit

## Pattern

BaseCoat skill audit checks: token budget (words*1.35>500), description length (<150 chars), required frontmatter fields, eval.yaml presence, USE FOR/DO NOT USE FOR triggers.

## Evidence

- Source: Sprint 28 — scripts/audit-skills.ps1 created in issue #852

## Does NOT apply to

- Project-specific implementations that override this pattern