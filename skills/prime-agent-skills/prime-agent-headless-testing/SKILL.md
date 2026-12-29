---
name: prime-agent-headless-testing
description: Tier-0 test workflow for Prime Agent UI (merida): fully headless gpui tests, env-gated release tracing, frame budgets, and the mbpro gate. Use when a UI action is slow or broken, or when adding a UI regression test.
---

# Prime Agent headless testing (tier 0)

Tier 0 means every UI claim is checked by a test that drives the real views through gpui headless (`TestAppContext` / `VisualTestContext`). No window, no desktop keystrokes, no mocked views. A real window or GPU check is a manual step on a built drop, after tier 0 passes.

## Pieces

| Piece | Where | Role |
|---|---|---|
| Harness | `crates/pa-merida/tests/timing/mod.rs` | `open_headless`, `apply_rows`, `transcript_rows`, `timed_frame`, `timed_keystroke`, `timed_rows_event`, `Samples` |
| Frame budget tests | `tests/facet_switch_trace.rs` | every facet pair plus 3D demo open and close, debug and release, whole-run budget |
| Session view timing | `tests/session_view_timing.rs`, `tests/facet_frame_timing.rs` | long transcript, tree, side pane, typing, row events |
| Input and a11y tests | `tests/a11y_headless.rs`, `tests/session_tree.rs` | stub daemon, drive keys and clicks, read the a11y tree |
| Release tracing | `src/facet_trace.rs`, env `PA_MERIDA_TRACE_FACET=1` | one stderr line per switch: total, `app_render`, `transcript_render`, `other` |

Trace line: `pa-merida facet-switch SessionTree->Chat total=297.3ms app_render=0.0ms transcript_render=6.9ms other=290.3ms`. Off costs one atomic load. The test platform never fires `on_next_frame`, so tests call `facet_trace::finish()` themselves.

## Loop for "X is slow" or "X is broken"

1. Get the exact case from the user: which action, from which view to which. Do not guess.
2. Measure in release first (`cargo test --release ... -- --nocapture`). Debug numbers are about 10x off (3.5 s against 300 ms for the same switch).
3. Read the trace split. Element build small and `other` large means layout and paint, not state.
4. Write the failing test first: a budget with about 2x headroom over the measured fast path, or a behavior test (key, click, visible rows) that is red without the fix.
5. Fix in the owning file only. Commit test, fix and `.changes/<label>.md` together.
6. Tighten the budget to the new measured number with 2x headroom (switch to Chat: 650 ms to 25 ms after virtualizing the transcript).
7. Run the gate. Compare against the baseline failures, not against zero.
8. Say what is not verified: real window, real text shaping, row heights with real fonts, real display GPU paint.

## Rules that came from real mistakes

- Never gate a perf test on `debug_assertions`. It then never runs in release, where the user runs it.
- Warm up one frame before timing. The first draw pays text-system setup.
- Load data through the same path the app uses (`UiUpdate::Rows`), not a shortcut.
- One discriminating test per behavior. No test for static values or removed logic.
- Wait on observable readiness. No fixed sleeps, no retry-to-green.
- A virtualized list needs a test that only the visible rows are built (a11y tree under 200 of 2000 rows).

## Where to run

- Build and run non-GPU tests on mbpro, through `bq` and `target-slot` (`~/bin/target-slot --repo prime-agent cargo <slot> -- test ...`). Local only if mbpro is unreachable or short on disk.
- One cargo at a time machine-wide. Check `pgrep -af '[c]argo (test|build)'` first. Never run `pkill`. Never kill another worker's cargo.
- `-j6`, fall back to `-j4` if swap passes 3 GB or an OOM kill appears. Watch with `scripts/merida/mb-build-watch.sh`.
- GitHub is unreachable from mbpro. Push the branch from here: `git push -f <user>@<mbpro-host>:Projects/buildbot/repos/prime-agent HEAD:refs/heads/<branch>`.
- Run each long job detached with a log. Wait in the same cell with `asyncio.sleep` and poll. Never end a turn while a job runs. Never queue duplicate or red-first jobs on your own.
- mbpro's iGPU (Intel Haswell) runs wgpu on GLES and fails the bevy shadow shader. The 6 bevy GPU tests (`graph_3d_wgpu` and friends) fail there on every commit. Run GPU tests (bevy, wgpu, graph_3d, render benchmarks) only on macpro, the machine with the real GPU.

## Gate

`make mb-build-watch-test` for scripts. `cargo test -p pa-merida --test <your test>` plus `--lib`. Run the GPU tests on macpro, not on mbpro. `clippy -p pa-merida` is blocked by existing `pa-ai` errors, so report it as blocked, not as passed. `cargo fmt --check` on touched files only; format own files with `rustfmt --edition 2024`.

## Report back

At most 10 lines: branch and sha, before and after ms, test names and results, what is not verified. Details go to `tmp/<label>.md`.
