---
subject: "ci:trivy-deb-install"
category: "convention"
confidence: 0.9
created: "2026-05-09"
applies_to: "all teams"
---

# Trivy Deb Install

## Pattern

Install Trivy via direct .deb download from GitHub releases, not the apt repo. The apt repo GPG key is intermittently unavailable, causing CI failures.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — .github/workflows/sbom-vuln-scan.yml:38-44, PR #118

## Does NOT apply to

- Project-specific implementations that override this pattern