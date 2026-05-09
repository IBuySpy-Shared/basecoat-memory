---
subject: "security:findings-to-issues"
category: "convention"
confidence: 0.9
created: "2026-05-09"
applies_to: "all teams"
---

# Findings To Issues

## Pattern

Trivy CVE and CodeQL alerts only exist in CI logs/UI by default. Automate findings-to-issues: trigger on workflow_run completion, download trivy-vulnerability-report artifact (artifact name is stable), query code-scanning/alerts API, deduplicate by CVE ID in issue title.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — .github/workflows/findings-to-issues.yml, issue #392

## Does NOT apply to

- Project-specific implementations that override this pattern