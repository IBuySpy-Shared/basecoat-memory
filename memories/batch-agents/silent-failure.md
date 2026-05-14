---
subject: "batch-agents:silent-failure"
category: "fleet-execution"
confidence: 0.95
created: "2026-05-14"
applies_to: "all teams"
---

# Silent Failure

## Pattern

Background agents can silently fail to push commits while reporting success. Always verify with 'git log origin/main..origin/<branch> --oneline' before trusting a PR exists. The batch1 agent for Sprint 29 reported PR #865 but never pushed commits; batch2 agent covered its agents instead.

## Evidence

- Source: Sprint 29 session — s29-triggers-batch1 agent reported PR #865 but branch had 0 commits ahead of main; batch2 agent (PR #866) included all batch1 agents in its squash

## Does NOT apply to

- Project-specific implementations that override this pattern