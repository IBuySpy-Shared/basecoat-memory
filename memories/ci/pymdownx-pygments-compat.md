---
subject: "ci:pymdownx-pygments-compat"
category: "anti-pattern"
confidence: 0.93
created: "2026-05-09"
applies_to: "all teams"
---

# Pymdownx Pygments Compat

## Pattern

pymdown-extensions==10.8.1 passes filename=None to Pygments HtmlFormatter causing AttributeError in MkDocs builds. Pin pymdown-extensions>=10.11.2 and Pygments>=2.18.0.

## Evidence

- Source: IBuySpy-Shared/gh-devops-runners — requirements-docs.txt, MkDocs build failure 2026-05-09

## Does NOT apply to

- Project-specific implementations that override this pattern