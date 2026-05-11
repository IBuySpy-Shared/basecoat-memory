---
subject: "security:token-cli-exposure"
category: "convention"
confidence: 0.92
created: "2026-05-11"
applies_to: "all teams"
---

# Token Cli Exposure

## Pattern

Pass API tokens to subprocesses via environment variables, not CLI arguments; require explicit token input (--api-token or API_TOKEN) and avoid placeholder defaults.

## Evidence

- Source: IBuySpy-Shared/basecoat performance-testing/scripts/run-all-tests.py (May 2026), Code scanning alert #31 (py/clear-text-logging-sensitive-data)

## Does NOT apply to

- Project-specific implementations that override this pattern