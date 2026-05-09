---
subject: "docs:pymdownx-pygments-crash"
category: "convention"
confidence: 0.95
created: "2026-05-09"
applies_to: "all teams"
---

# Pymdownx Pygments Crash

## Pattern

pymdown-extensions 10.8.1 crashes with Pygments >= 2.18: AttributeError NoneType has no attribute replace in HtmlFormatter. Pin pymdown-extensions>=10.11.2 and Pygments==2.18.0.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners requirements-docs.txt

## Does NOT apply to

- Project-specific implementations that override this pattern