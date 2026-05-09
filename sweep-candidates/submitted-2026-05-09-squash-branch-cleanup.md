---
subject: "git:squash-branch-cleanup"
domain: "git"
source: "IBuySpy-Shared/basecoat"
submitted: "2026-05-09T13:46:59Z"
type: "active-submission"
---

## Fact

Squash-merged branches do not appear in --merged output. Use 'gh pr list --state all --head <branch>' to verify before deleting.

## Evidence

https://github.com/IBuySpy-Shared/basecoat/issues/618

## Does NOT apply to

<!-- Fill in before promoting: specific conditions where this pattern breaks down -->

## Scope check

- [ ] Applies broadly to this type of repo (not just one internal project)
- [ ] Free of product names, internal system names, org-specific tooling
- [ ] Has held true across ≥ 3 sprints or ≥ 2 similar incidents
- [ ] Another team would change their behavior based on this
