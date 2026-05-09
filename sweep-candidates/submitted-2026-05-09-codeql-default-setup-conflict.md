---
subject: "ci:codeql-default-setup-conflict"
domain: "ci"
source: "IBuySpy-Shared/gh-devops-runners"
submitted: "2026-05-09T14:20:18Z"
type: "active-submission"
---

## Fact

CodeQL default setup must be disabled when using an advanced workflow config. Leaving both enabled causes 'cannot be processed when the default setup is enabled' errors.

## Evidence

https://github.com/IBuySpy-Shared/gh-devops-runners/blob/main/.github/workflows/codeql.yml

## Does NOT apply to

<!-- Fill in before promoting: specific conditions where this pattern breaks down -->

## Scope check

- [ ] Applies broadly to this type of repo (not just one internal project)
- [ ] Free of product names, internal system names, org-specific tooling
- [ ] Has held true across ≥ 3 sprints or ≥ 2 similar incidents
- [ ] Another team would change their behavior based on this
