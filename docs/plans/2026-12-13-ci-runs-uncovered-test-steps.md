---
canonical: decisions:docs/plans/2026-12-13-ci-runs-uncovered-test-steps.md
phases: [5]
ticket: decisions:follow-ups/f184-ci-skips-different-command-steps
canonical-plan-id: p-01M9Q0JGSKQCJ2V4N5BFG3YEV7
status: done
---
Part of [CI runs uncovered test steps](https://github.com/fredericrous/decisions/blob/main/docs/plans/2026-12-13-ci-runs-uncovered-test-steps.md).

This repository's phase drops the `if: ${{ !contains(fromJSON(steps.attest.outputs.gates), '<gate>') }}`
lines greengate's tree-parity check flags: those steps run another command
than the laptop gate, so no attestation covers them.

## Code review

- cluster-vision: backend, platform (CI workflow `if:` lines, no code)

## Verification

Observed 2026-12-13 in the worktree, before the push:

- `greengate run tree-parity --all-files`: 2 `!` lines on origin/main (ci.yaml:177, :181) → 0 after.
- `git diff origin/main -- .github/workflows`: 2 deletions, 0 additions, both `if: ${{ !contains(…, 'pre-push-run-tests-js') }}`; the `Go test` step keeps its `if:` (it runs the gate's own command).
- In `web/`: `npm ci` exit 0, `npm run typecheck` exit 0, `npm run test:run` exit 0 (7 files, 42 tests).
- `git status --short` after the local runs: empty.
- Baseline: last CI push run 131 s. The `web` job sets no `timeout-minutes` (360-minute default).

## Implementation review

- implementation-review (opus): approve-with-changes; Verification recorded here and in the canonical plan, phase ticked there (48k, 38 s).
- backend (sonnet): approve; the `web` job's missing `timeout-minutes` is deliberate: it predates this change, filed as a follow-up (38k, 28 s).
- platform (sonnet): approve; same timeout note, same disposition (34k, 24 s).
