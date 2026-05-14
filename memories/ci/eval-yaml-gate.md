---
subject: "ci:eval-yaml-gate"
category: "testing"
confidence: 0.95
created: "2026-05-14"
applies_to: "all teams"
---

# Eval Yaml Gate

## Pattern

eval.yaml CI gate added to tests/run-tests.ps1 — fails build if any skills/* directory is missing eval.yaml. Added in sprint 28 (#851).

## Evidence

- Source: Sprint 28 — tests/run-tests.ps1, issue #851

## Does NOT apply to

- Project-specific implementations that override this pattern