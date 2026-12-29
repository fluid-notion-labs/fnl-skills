---
name: prime-agent-jj-workflow
description: Prime Agent house jj (Jujutsu) workflow rules (workspaces, divergent commits, merge validation, CARGO_TARGET_DIR isolation). Use when working with jj repos in the prime-agent workspace.
---

# Prime Agent JJ Workflow

**Source of truth:** `/data/projects/explorations/vendor/prime-agent/AGENTS.md` + global memories

## Core Commands

| Task | Command |
|---|---|
| Remove workspace | `jj workspace remove <name>` (removes worktree+dir, auto-abandons empty wc commit) — NO `jj workspace delete` in jj 0.46 |
| Merge validation | Verify child death before respawn: send message + wait reply, check workspace jj state (`diff --stat`) |
| Stale WC protection | Snapshot WC after editing, or `update-stale` can silently revert files in multi-workspace colocated repos |

## Critical Gotchas

1. **Divergent WC commit twins**: When two workspaces (default + topic) end up on SAME change and one checkout drifts, the other workspace materializes an older snapshot — edits can be lost
2. **CARGO_TARGET_DIR isolation**: Two checkouts of same workspace (live vendor tree + jj workspace) MUST NOT share one `CARGO_TARGET_DIR` — cargo keys artifacts by path
3. **Multi-workspace stale WC**: In colocated jj repos with multiple workspaces, a sibling's rebase rewrites shared ancestors and marks other workspaces' WC stale

## Merge-Session Mechanics

From `clanker_mechanics_jj_workspace_remove_stale_ws_sibling_reply_by_sessionid` memory:
- Use `jj workspace remove <name>` for stale workspaces
- Validate merge with explicit checks before considering work done
