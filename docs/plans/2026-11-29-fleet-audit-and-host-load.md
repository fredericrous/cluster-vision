---
canonical: decisions:docs/plans/2026-11-29-fleet-audit-and-host-load.md
phases: [1]
status: done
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

## Verification
- Release-mode audit, `npm --prefix web audit --omit=dev` (fresh): before 1 high (`effect`, GHSA-7589-6fvf-x4pw); after 0 vulnerabilities.
- `npm --prefix web ls effect`: one `effect@3.22.5`, greenrack-ui deduped onto it. The lockfile diff changes only effect's version, resolved URL and integrity.
- `npm --prefix web run typecheck`, `run lint`: exit 0. `npm --prefix web test -- --run`: 7 files, 42 tests pass.
- Install used `--before=2026-11-22` (effect 3.22.5 published 2026-11-19).
- Not run: `npm run build` (host slots full, queue wait exceeded); CI builds it. No test imports `effect`: the audit is the evidence, the suite a regression check.

## Implementation review
- implementation-review (opus): approve-with-changes; Phase 1 ticked, PR-run conclusion goes in the PR body (not knowable before the push); pointer plan is the first commit.
- backend (opus): approve; low: the suite does not exercise effect, the audit is the evidence (stated above).
- lang:typescript (opus): approve; no findings.
