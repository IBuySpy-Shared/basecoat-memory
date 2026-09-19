---
subject: "ci:trivy-deb-install"
category: "convention"
confidence: 0.85
created: "2026-09-18"
applies_to: "ephemeral Debian-based CI runners"
fact: "When Trivy apt repository keys are unreliable, install a version-pinned official .deb release directly and verify the downloaded artifact."
citations: "https://trivy.dev/latest/getting-started/installation/"
---

# Trivy package installation

## Pattern

On ephemeral Debian CI runners, use a version-pinned official `.deb` package
when adding the Trivy apt repository introduces an unreliable key-fetch step.

## Evidence

- Trivy documents direct Debian package installation.
- Repeated CI failures have been isolated to repository-key availability.

## Does NOT apply to

- Managed runner images where Trivy is preinstalled or an apt mirror is reliable.
