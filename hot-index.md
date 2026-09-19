# Shared Memory Hot Index

> Last synced: 2026-09-18
> Memories: 5 entries across 1 domain

This file is the shared L2 hot cache. It loads at session start (~500 tokens).
Deep memories are in `memories/{domain}/` and loaded on demand.

## Trigger Map

Add entries here only after the full memory file is merged in `memories/`.
Format: `| trigger keywords | one-line pattern | domain:subject | confidence |`

### CI

| Trigger | Pattern | Subject | Confidence |
|---|---|---|---|
| PowerShell param block, script parameters | Put `param()` before executable script statements. | ci:powershell-param-position | 0.98 |
| required checks, branch rules, check context | Require emitted check-run names, not assumed job IDs. | ci:required-status-check-names | 0.97 |
| PowerShell interpolation, colon after variable | Use `${var}:text` when a colon follows an expanded variable. | ci:powershell-colon-interpolation | 0.98 |
| Trivy install, apt key, Debian CI | Prefer a pinned official `.deb` when repository keys are unreliable. | ci:trivy-deb-install | 0.85 |
| Packer Azure, resource group cleanup | Isolate every build in a dedicated temporary resource group. | ci:packer-temp-rg-isolation | 0.99 |

### Security

| Trigger | Pattern | Subject | Confidence |
|---|---|---|---|
| *(no entries yet)* | | | |

### Architecture

| Trigger | Pattern | Subject | Confidence |
|---|---|---|---|
| *(no entries yet)* | | | |

### Testing

| Trigger | Pattern | Subject | Confidence |
|---|---|---|---|
| *(no entries yet)* | | | |

---

*To add an entry: contribute a memory file first, then update this index in the same PR.*
