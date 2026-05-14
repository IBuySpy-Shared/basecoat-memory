---
subject: "workflow:batch-conflicts"
category: "workflow"
confidence: 0.95
created: "2026-05-14"
applies_to: "all teams"
---

# Batch Conflicts

## Pattern

When dispatching parallel agents for batch file creation, add/add conflicts occur if agents pick up overlapping skill sets. Resolve with git rebase --theirs then force-push.

## Evidence

- Source: Sprint 27 session — PRs #855/#856 required rebase due to add/add conflicts on dotnet-modernization, gitops, lexicon

## Does NOT apply to

- Project-specific implementations that override this pattern