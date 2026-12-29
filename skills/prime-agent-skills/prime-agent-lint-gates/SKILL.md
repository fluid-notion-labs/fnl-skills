---
name: prime-agent-lint-gates
description: Prime Agent house lint discipline and merge gates (zero warnings, clippy, fmt, parity-diff evidence). Use when preparing PRs or reviewing changes in the prime-agent workspace.
---

# Prime Agent Lint & Merge Gates

**Source of truth:** `/data/projects/explorations/vendor/prime-agent/AGENTS.md` — Lint discipline / Merge gates / Performance sections

## Lint Discipline

- **Zero-warning posture**: merge gates run `fmt + clippy + tests` at `-D warnings`
- Keep enabled lint set deliberate and selective; enable new lint family only with every current site fixed in same change
- Explain lint exceptions next to `#[allow(...)]` or workspace config; keep exceptions narrow
- `deny.toml` advisory ignores need a reason and review date

## Merge Gates (run `make check` locally)

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

## Parity-Diff Evidence (REQUIRED for user-visible surfaces)

Every PR touching user-visible surfaces must include parity-diff evidence showing TS-binary comparison:

1. **Rendered output** — frame-diff vs TS binary
2. **Interactive behavior** — same input handled identically (keys, mouse, timing)
3. **Wire parity** — byte-compare TS daemon traffic for protocol changes
4. **User-visible invariants** — every user action produces same visible reaction as TS

## Ownership Compliance

PRs must state:
- Crate README scope/non-goals/public API compliance
- Dependency direction compliance
- Change class: internals / new `pub` surface / new dependency or cross-crate re-export (architectural)

## Performance (UI Critical Path)

- Nothing user-visible awaits network/disk/background bookkeeping
- Telemetry is fire-and-forget from user-facing code (`pa-telemetry` background worker owns delivery)
- Fire-and-forget boundaries need red-first test: hanging sink must not delay paint
