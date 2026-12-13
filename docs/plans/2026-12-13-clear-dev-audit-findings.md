---
status: done
branch: prog/follow-ups/f183-dev-only-audit-cluster-activity
repos: [cluster-vision, activity-vision]
adrs: []
ticket: decisions:follow-ups/f183-dev-only-audit-cluster-activity
plan-id: p-01M9Q1192VS0M5EV7ERD4N2BFS
---
# Clear the npm audit findings

## Review panel

👉 **Decide:** none — approve if a lockfile refresh plus happy-dom 21 clears both audits without code changes.
📍 cluster-vision, activity-vision · 2 phases · next: Phase 1. Panel: backend, lang:typescript, tui, unix (sonnet).
**Changed by review:** dompurify needs no override change (measured); cluster-vision floor `^7.18.7`; exit-code and `npm ls` checks.
**Verdicts:** round 2: 3 approve, 1 approve-with-changes; 4 carried; words 528 → 736 (×1.39, mostly corrections of wrong statements); remove 0, merge 0. codex: not run (ticket session).
📄 Full reviews: [2026-12-13-clear-dev-audit-findings.reviews.md](2026-12-13-clear-dev-audit-findings.reviews.md)

## Picture

```
 today                               after this plan
 -----                               ---------------
 push --> npm audit --> warn (6 pkgs)  push --> npm audit --> 0 found
          (old lockfile pins)                 (refreshed lockfile)
```

A push used to warn on every audit finding; after this plan the lockfile
resolves fixed versions and the audit finds nothing.

## Goal

Every push of cluster-vision (`web/`) and activity-vision warns on its
`npm audit` findings. Clear them by lockfile refreshes inside the ranges the
packages already allow, plus two range edits (cluster-vision's happy-dom to
the 21 major, react-router floors to 7.18.7), as f37 did for customer-vision, so the audit
warning is gone and no waiver is needed.

## Non-goals

- No major upgrade: react-router stays on 7 (8.x is its own migration),
  cross-spawn stays on 7, eslint stays on 9.
- No new waiver; the braces waiver in activity-vision is left as it is.
- No code change outside `package.json` and `package-lock.json`. The refresh is a targeted `npm update <named packages>`, never a bare `npm update`.
- happy-dom 20 to 21 in cluster-vision is the one major move: dev-only, the test runner's DOM, covered by `test:run` (activity-vision is already on 21).

## Code review

- cluster-vision: none — dependency ranges and lockfile only; typecheck, lint, tests and build exercise them
- activity-vision: none — dependency ranges and lockfile only; `npm run check` exercises them, the react-router 7.18.7 runtime patch included (build and route tests)

## Behaviour

`npm audit` (dev included) measured on 2026-12-13 at origin/main:

| Package | Path | Advisories | Fix |
| --- | --- | --- | --- |
| happy-dom 20.14.6 (cluster-vision only, dev) | direct | GHSA-834v-8h66-3h79, GHSA-c8p4-j97h-3vg8 | range `^21.0.4` |
| ws 8.22.0 (dev) | happy-dom | GHSA-37g9-w4hg-h9qr | lockfile to the highest 8.x the range allows, 8.23.2 on 2026-12-13 (happy-dom allows `^8.21.0`); `npm ls ws` confirms it |
| cross-spawn 7.0.6 (dev) | eslint | GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f | lockfile to 7.1.2 (eslint allows `^7.0.6`) |
| minimatch 10.2.6 (dev) | typescript-eslint's typescript-estree | GHSA-g3hv-75wg-m249, GHSA-c859-jr93-m5j4 | `npm update @typescript-eslint/parser` (and `typescript-eslint` where direct) to 8.75, whose typescript-estree asks `^11.0.1`; minimatch 11.0.13 needs node `20 || >=22`, inside both floors. eslint's own minimatch 3.1.5 is outside the advisory ranges |
| react-router 7.18.4 (production) | direct | GHSA-2rq8-3rm6-2w8f, GHSA-qhgm-jj2j-75wj | 7.18.7, the patch line; activity-vision pins all four `react-router` / `@react-router/*` to `7.18.7` (it pins its framework packages exactly), cluster-vision raises its `^` floors to `^7.18.7` |
| dompurify 3.4.17 (production, cluster-vision only) | mermaid | GHSA-hrxw-jjj6-2g2j, GHSA-qm7q-q8h9-jg8q | lockfile to 3.5.1: mermaid 12.3.0 asks `^3.4.17` and the existing override is `^3.4.17`, both admit 3.5.x (3.5.0 fixes both), so no range changes |

The ticket names the dev findings; react-router and dompurify are
production findings in the same audit, fixed by the same lockfile refresh
on a patch or minor line, so they ride along: they are what refuses a
`v*` tag, and leaving them keeps the warning.

After the change, `npm audit` in `cluster-vision/web` and in
`activity-vision` reports 0 vulnerabilities.

## Phases

- [x] Phase 1 — cluster-vision: `web/package.json`, `web/package-lock.json`
- [x] Phase 2 — activity-vision: `package.json`, `package-lock.json`

## Decision log

- 2026-12-13 — Lockfile refreshes instead of overrides for ws, cross-spawn and minimatch, because every parent's range already admits the fixed version; an override would outlive its reason.
- 2026-12-13 — react-router and dompurify included though production, because they are in the same audit and the fix is a patch or minor move.

## Verification

- Phase 1: `npm ci && npm audit` in `web/` → exits 0, 0 vulnerabilities → `npm ci` exit 0, `found 0 vulnerabilities`, exit 0
- Phase 1: `npm ls ws cross-spawn minimatch react-router dompurify` → ws 8.23.x, cross-spawn 7.1.x, minimatch 11.0.13 under typescript-estree, react-router 7.18.7, dompurify 3.5.x → ws 8.23.2, cross-spawn 7.1.2, minimatch 11.0.13 under typescript-estree 8.75.0 (eslint's own 3.1.5 stays, outside the ranges), react-router 7.18.7, dompurify 3.5.1
- Phase 1: `npm run typecheck`, `npm run lint`, `npm run test:run`, `npm run build` in `web/` → each exits 0 → each exit 0; 42 tests in 7 files
- Phase 2: `npm ci && npm audit` → exits 0, 0 vulnerabilities (braces is not listed by `npm audit` today; if it appears, record it and stop, no new waiver) → `npm ci` exit 0, `found 0 vulnerabilities`, exit 0; no braces
- Phase 2: `npm ls ws cross-spawn minimatch react-router` → as Phase 1 → ws 8.23.2, cross-spawn 7.1.2, minimatch 11.0.13 under typescript-estree 8.75.0, react-router 7.18.7
- Phase 2: `npm run check` → exits 0 → exit 0; 167 tests (3 skipped), 3 pg tests, build
- Each phase: `git diff --name-only origin/main` lists only the plan, `package.json` and `package-lock.json`; the push's own audit gate prints no finding → cluster-vision: the plan, its reviews sidecar, `web/package.json`, `web/package-lock.json`; activity-vision: the pointer plan, `package.json`, `package-lock.json`; every lockfile `resolved` URL is registry.npmjs.org. The push gate's result is in the PR

## Implementation review

- cluster-vision: approve-with-changes, opus (34k, 37 s). Fixed: phase ticks and observed Verification here. PR body names `@isaacs/nonrecursive-glob-match` 1.1.0 (minimatch 11's new dev-only transitive).
- activity-vision: approve-with-changes, opus (46k, 44 s). Same two fixes; npm re-sorted `@greenharness/greenspotter-eslint-config` in devDependencies, range unchanged, named in the PR.

## Outcome

Both audits report 0 vulnerabilities with no override and no waiver. `npm update` of a named top-level package does not move a deduped transitive copy: typescript-eslint stayed 8.72.2 until every `@typescript-eslint/*` package was named. Carried from the panel: the Goal's edit count omits activity-vision's pin move (recorded here).

<!-- panel: repos=cluster-vision,activity-vision reviewers=backend,lang:typescript,tui,unix body-sha=0c690bbbd174 -->
