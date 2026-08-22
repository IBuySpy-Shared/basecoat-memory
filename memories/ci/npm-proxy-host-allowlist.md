---
subject: "ci:npm-proxy-host-allowlist"
category: "convention"
confidence: 0.65
created: "2026-08-22"
applies_to: "teams behind a federating corporate npm proxy"
---

# Validate npm lockfile hosts with an allow-list + integrity check, not exact match

## Pattern
Federating npm proxies serve tarballs from multiple backing hosts. Validate
lockfile hosts with an allow-list + public-registry deny-list, not exact
match, and assert `integrity` is present — that hash is the real pin.

## Evidence
- Validated in 1 session so far (root-caused recurring false failures across
  Dependabot and CI runs in one repo behind a Microsoft-style npm proxy).
- Context: applies when `.npmrc` uses `replace-registry-host=never` with a
  proxy that federates to backing artifact feeds.
- Does NOT apply to: proxies that always normalize `resolved` to their own
  host, or repos with no custom lockfile-host policy check at all.
- Needs further validation across additional sessions/repos before promotion
  to high confidence per this repo's evidence bar.

## Source
IBuySpy-Dev/FakeCMS npm-policy validator fix (RCA + fix PR), anonymized.
