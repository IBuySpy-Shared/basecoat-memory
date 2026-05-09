---
subject: "infra:gallery-image-def-immutable"
category: "anti-pattern"
confidence: 0.99
created: "2026-05-09"
applies_to: "all teams"
---

# Gallery Image Def Immutable

## Pattern

Azure Compute Gallery image definition properties (e.g. IsAcceleratedNetworkSupported) are immutable after creation. Adding or changing feature flags on existing image definitions causes deployment errors.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — infra/images/main.bicep, PR #165, PR #175, Azure error: PropertyChangeNotAllowed

## Does NOT apply to

- Project-specific implementations that override this pattern