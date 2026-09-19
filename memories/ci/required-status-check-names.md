---
subject: "ci:required-status-check-names"
category: "convention"
confidence: 0.97
created: "2026-09-18"
applies_to: "GitHub branch rules and rulesets"
fact: "Required status-check contexts must exactly match emitted check names; configure branch rules from observed check runs, not workflow job IDs."
citations: "https://docs.github.com/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/troubleshooting-rules"
---

# Required status check names

## Pattern

Configure required checks from the names emitted by completed check runs. Do not
assume a workflow job key is the required-check context.

## Evidence

- GitHub rules resolve required checks by check-run context.
- Reproduced across rulesets when display names differ from workflow job IDs.

## Does NOT apply to

- Rules that require an entire workflow by workflow identity.
