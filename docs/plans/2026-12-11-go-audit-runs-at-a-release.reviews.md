# Full reviews: Go audit runs at a release

Round 1: backend approve-with-changes (tag-only step never exercised; DB outage cost), lang:go approve-with-changes (negative check, go.mod/Dockerfile equality), platform approve-with-changes (rejected: `cd tools` does nothing, measured to switch the toolchain), unix approve-with-changes (both audits run, RUNNER_TEMP, timeout), tui approve-with-changes (failure text).
Round 2 and two deltas: all five approve. Carried into implementation: wall time of the step on the first tag; a local stub run of the step (`exit 3`, `exit 1`).
