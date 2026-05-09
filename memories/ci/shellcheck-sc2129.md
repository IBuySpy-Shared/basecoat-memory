---
subject: "ci:shellcheck-sc2129"
category: "convention"
confidence: 0.9
created: "2026-05-09"
applies_to: "all teams"
---

# Shellcheck Sc2129

## Pattern

shellcheck SC2129: replace multiple cmd >> file lines with grouped redirect cmd1; cmd2 > file in GitHub Actions run: blocks.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners findings-to-issues.yml

## Does NOT apply to

- Project-specific implementations that override this pattern