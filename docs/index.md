# BaseCoat Shared Memory

The shared org memory layer for BaseCoat AI agents — curated patterns, architectural decisions, and proven knowledge across all teams.

## What is this?

```mermaid
flowchart LR
    S[Session / L0] -->|promotes to| T[Team SQLite / L1]
    T -->|promotes to| H[Hot Index / L2]
    H -->|backed by| M[Memory Domains / L3]
    M -->|governance| G[Org Platform Team / L4]
```

The memory hierarchy:

| Tier | Location | Loaded when | Who writes |
|---|---|---|---|
| L0 | In-session SQLite | Always | Agent automatically |
| L1 | Team repo SQLite | On session start | Team agents |
| L2 | `hot-index.md` (this repo) | On session start | PR review |
| L3 | `memories/` domains (this repo) | On demand | PR review |
| L4 | Governance / pruning | Quarterly | Platform team |

## Quick Start

```bash
# Configure in your BaseCoat fork
export BASECOAT_SHARED_MEMORY_REPO="IBuySpy-Shared/basecoat-memory"

# Sync at session start
pwsh scripts/sync-shared-memory.ps1
```

## Contributing

See [Contributing](contributing.md) — open a PR with a new file in `memories/{domain}/`. The memory-curator agent reviews it.
