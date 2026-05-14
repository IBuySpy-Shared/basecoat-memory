---
subject: "testing:eval-yaml-format"
category: "testing"
confidence: 0.95
created: "2026-05-14"
applies_to: "all teams"
---

# Eval Yaml Format

## Pattern

eval.yaml routing suites use: name, description, skill path, scenarios with id/input/expect_activation. 3 positive + 2 negative scenarios per skill.

## Evidence

- Source: skills/security/eval.yaml, skills/backend-dev/eval.yaml — sprint 27 batch PRs #853-#856

## Does NOT apply to

- Project-specific implementations that override this pattern