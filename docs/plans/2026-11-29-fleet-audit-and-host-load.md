---
canonical: decisions:docs/plans/2026-11-29-fleet-audit-and-host-load.md
phases: [1]
status: active
branch: prog/follow-ups/f139-fleet-audit-and-host-load
repos: [cluster-vision]
---
# Move effect past GHSA-7589-6fvf-x4pw

Pointer to the canonical plan in the decisions repository (programme
follow-ups, ticket f139). This repository's phase: `effect` in `web/package.json`
moves from `^3.21.0` to `^3.22.5` (lockfile 3.21.0 to 3.22.5), clearing the
high production finding that would refuse a `v*` tag.

## Code review
- cluster-vision: backend, lang:typescript (unix, tui left out: no command line change)
