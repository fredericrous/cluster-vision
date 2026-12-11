---
status: done
branch: prog/follow-ups/f42-cluster-vision-go-audit-not-run
repos: [cluster-vision]
adrs: []
ticket: decisions:follow-ups/f42-cluster-vision-go-audit-not-run
plan-id: p-01M9KDCA6A2VJYXQR6TY908758
---
# Go audit runs at a release

## Review panel
none — approve if the bet holds: the release workflow, not the offline-prone pre-push hook, is where an unaudited tree refuses to ship.
📍 cluster-vision · 1 phase · 1 release · next: Phase 1. Panel: backend, lang:go, platform, unix, tui (sonnet-5-5).
**Changed by review:** negative check and measured negative run; root audit blocks while `tools/` warns; install-failure and exit-code annotations.
**Verdicts:** 5 approve after 3 rounds; carried: first-tag wall time, local stub run of the step; words 334 → 579 (×1.73, accepted fixes of wrong or unverifiable statements); remove 0, merge 0.
📄 Full reviews: docs/plans/2026-12-11-go-audit-runs-at-a-release.reviews.md

## Goal
cluster-vision's Go tree is audited at every `v*` tag, whatever the pushing host did. v0.25.6 shipped unchecked: greengate's `audit-go` could not run twice, and "could not run" never refuses a tag.

## Non-goals
- No change to greengate: `tools/` (tool directives, no packages) is audited by `govulncheck tool` since greengate#573 (f140), and `could not run` stays a warning on a push, by its own header (a hook may be offline; a refusing gate teaches `--no-verify`).
- No gate on pull requests: the new step runs on a `v*` tag only.

## Code review
- cluster-vision: backend, lang:go, platform, unix, tui

## Behaviour
- Root module: `govulncheck ./...` reports 0 affected. It reported 1 (GO-2026-7051, `golang.org/x/net` v0.60.0, called from `internal/agent/client.go`) and 3 standard-library ones (GO-2026-7049/7051/7052, net/http, fixed in Go 1.26.12). `go.mod` moves to `go 1.26.12` and `golang.org/x/net` v0.64.0; the Dockerfile builder image to `golang:1.26.12-alpine`.
- The release path (`release.yaml` calls `ci.yaml` on the tag) runs `govulncheck ./...` (blocking) and `govulncheck tool` in `tools/` (warning only: developer tools do not ship, as greengate treats them since f140; measured with the CI-pinned Go 1.27.1, `tools/` shows 3 net/http findings fixed in 1.27.5). A root finding or a root audit that cannot run fails the job, so the tag's image does not build (`build` needs `ci`). The release runner is never offline: this is where an unchecked tree refuses to ship. Any non-zero exit of the root audit (3 findings, 1 or 2 could not run) fails the job. Accepted costs: a vuln.go.dev outage, a failed download of the Go 1.27.1 toolchain that `tools/` switches to, or a newly disclosed advisory blocks the tag; recovery is a re-run of the job or a dependency bump, and the fix is the next patch version (a tag is never moved). No skip flag. Added job time: estimate under 2 min, not measured. The step has a 10-minute timeout, is named `govulncheck (release tags only)`, and prints an `::error::` line (at most 100 characters) when the root audit fails (exit 3: `vulnerabilities found; bump the module, tag the next patch`; other: `could not run (exit N); the tag is NOT audited, re-run the job`) or the govulncheck install fails; the `tools/` audit prints a `::warning::` only.
- The pre-push `could not run` stays a warning. This is the decision, recorded here: refusing at the hook would move the enforcement to the one place that is sometimes offline.

## Phases
- [x] Phase 1 — bump and release audit: `go.mod`, `go.sum`, `Dockerfile`, `.github/workflows/ci.yaml`

## Verification
- `govulncheck ./...` on the root with Go 1.26.12: 0 affected. `govulncheck tool` in `tools/` with Go 1.27.5: 0 affected (with the CI-pinned 1.27.1: 3 stdlib findings, warning only). `go build ./...`, `go vet ./...` exit 0.
- The step's `go install` from `tools/` with `GOTOOLCHAIN=go1.26.12+auto` (the CI local Go plus auto switching) and a clean `GOBIN`: the binary reports go1.27.1, and reads root and `tools/`. A govulncheck built by 1.26 refuses `tools/` (go list is 1.27), which is why it is built there. The pin v1.8.0 lives in the workflow alone.
- Negative check: the root audit on the pre-bump tree (x/net v0.60.0, go 1.26.11) exits non-zero.
- `go.mod`'s go version equals the Dockerfile's `golang:<ver>-alpine` tag.
- The step itself runs only on a tag: not exercised before the next release; its `if:` is read from the diff (under `workflow_call` `github.ref` is the caller's `refs/tags/v*`), and `release.yaml`'s `build` job `needs: ci`.

## Implementation review
- implementation-review (opus): approve-with-changes; Phase 1 ticked (fixed); the step runs on the first tag, wall time recorded then.
- backend, platform, unix, lang:go (sonnet): approve; lows only: first tag is the live test, pin v1.8.0 lives in the workflow (deliberate).
- tui (sonnet): approve-with-changes; three wording lows (name the module, label the go version line, "findings printed above") — deliberate: the annotations stay under the plan's 100-character cap and govulncheck's output sits just above them.
- Observed before the push: step body run locally with `$gv` false (exit 1, error lines), with the real binary under `go1.26.12+auto` (exit 0, one tools/ warning); root audit on the pre-bump tree exit 3, on the new tree 0.

<!-- panel: repos=cluster-vision adds=ops reviewers=backend,lang:go,platform,tui,unix body-sha=e4e6656ae141 -->
