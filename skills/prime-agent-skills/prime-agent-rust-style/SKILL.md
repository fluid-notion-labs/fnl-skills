---
name: prime-agent-rust-style
description: Prime Agent house Rust style rules (crate structure, naming, formatting, async patterns). Use when writing or reviewing Rust code in the prime-agent workspace.
---

# Prime Agent Rust Style

**Source of truth:** `/data/projects/explorations/vendor/prime-agent/AGENTS.md` — Style section

## Crate Structure

- Workspace crates prefixed `pa-` (pa-types, pa-telemetry, pa-agent, pa-ai, pa-models, pa-core, pa-daemon, pa-tui, pa-cli)
- One owned area per crate; `pa-types` is the only shared vocabulary crate
- Dependencies flow from composition root toward lower crates, never back upward
- See AGENTS.md for the dependency direction table

## Code Style

| Rule | Detail |
|---|---|
| Modules | Name for what they own (no `utils`, `common`) |
| Visibility | Private modules with explicit public API; internals `pub(crate)` |
| File size | < 2,000 lines (soft review signal) |
| Format args | Inline: `format!("{x}")` over positional |
| If statements | Collapse per `clippy::collapsible_if` |
| Closures | Prefer method refs over closures (`clippy::redundant_closure_for_method_calls`) |
| Match | Exhaustive; avoid wildcard arms |
| Traits | New traits need doc comments explaining role + expected behavior |
| Booleans/Options | NO opaque positional `bool`/`Option` — use enums, named methods, newtypes, or `/*param_name*/` comment |
| Async | Prefer native RPITIT: `fn foo(&self) -> impl Future<Output = T> + Send;` over `#[async_trait]` |
| Helpers | No single-use helper methods |
| Tracing | `#[tracing::instrument(...)]` on async fn definitions, not `.instrument()` at call sites |

## Layering with Skills

- Generic `rust-engineer` skill (`~/.pi/pi-gzero/skills/claude-skills/rust-engineer/`) = baseline
- **These house idioms OVERRIDE on conflict**
