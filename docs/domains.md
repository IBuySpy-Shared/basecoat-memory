# Memory Domains

Memories are organized by domain. Each domain maps to a subdirectory in `memories/`.

## Available Domains

| Domain | Path | Purpose |
|---|---|---|
| CI / GitHub Actions | `memories/ci/` | Workflow patterns, runner routing, parallelism limits |
| Security | `memories/security/` | Security decisions and constraints |
| Architecture | `memories/architecture/` | Cross-team architectural decisions |
| Testing | `memories/testing/` | Test patterns and conventions |
| Tooling | `memories/tooling/` | CLI tools, scripts, build tools |
| API | `memories/api/` | API design decisions |

## Adding a New Domain

1. Create `memories/{domain}/` directory
2. Add a `README.md` describing the domain's scope
3. Add memory files as `{slug}.md` with frontmatter:

```yaml
---
title: Short title
tags: [tag1, tag2]
confidence: high|medium|low
last_validated: YYYY-MM-DD
---
```

## Memory Lifecycle

```mermaid
flowchart TD
    A[Agent observes pattern] --> B[Stores in L0 session SQLite]
    B --> C{Recurring across 3+ sessions?}
    C -->|Yes| D[memory-promoter agent opens PR]
    C -->|No| E[Stays in L0, expires]
    D --> F[Peer review + memory-curator agent]
    F --> G[Merged to memories/ domain]
    G --> H[hot-index.md updated if high-frequency]
    H --> I[Available at next session start]
```
