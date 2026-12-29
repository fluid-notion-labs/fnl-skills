---
name: jj-cleanup
description: Removes the local jj bookmarks, revisions, and workspaces left behind by merged or closed GitHub pull requests, using the jj-cleanup binary through the `jj cleanup` / `jj cl` aliases. Use after a PR or stack merges or closes, when pruning stale bookmarks or workspaces, when `jj log` is cluttered with finished work, or when asked what is safe to delete locally. Also use to install jj-cleanup and its aliases when they are missing.
---

# jj-cleanup

[HotThoughts/jj-cleanup](https://github.com/HotThoughts/jj-cleanup) deletes the local bookmarks, revisions, and workspaces that outlive the GitHub PRs they were opened for. It plans first, shows exactly what it would remove, and asks before changing anything. It never removes files from a working copy.

## Install

If `jj cleanup` / `jj cl` report an unknown alias or `jj-cleanup` isn't on `PATH`, surface that to the user rather than installing silently (the installer pipes a remote script into `sh`):

```bash
curl -LsSf https://github.com/HotThoughts/jj-cleanup/releases/latest/download/jj-cleanup-installer.sh | sh
jj-cleanup util install-aliases    # writes `jj cleanup` and `jj cl` aliases
```

Or `cargo install --git https://github.com/HotThoughts/jj-cleanup`, then `jj-cleanup util install-aliases` (`--repo` scopes aliases to the current repository). Requires jj ≥ 0.44 and authenticated `gh` (owns all GitHub access). Verify: `jj-cleanup --version`.

## Commands

| Command | Effect |
|---|---|
| `jj cleanup list` | Print the plan. Dry run, never applies. |
| `jj cleanup` | Plan, prompt, apply. |
| `jj cleanup -y` | Plan and apply, no prompt. |
| `jj cleanup lock <bookmark>...` | Never treat these as candidates (repo-scoped config). |
| `jj cleanup unlock <bookmark>...` | Stop protecting them. |
| `jj cleanup util dump` | Gathered jj/gh state as JSON — debug "nothing to clean". |

Options: `--state merged` (default) / `closed`; `--scan quick` (default) / `deep` (every GitHub remote); `--dry-run`; `--no-fetch`; `--no-workspaces`; `--remove`; `-y`. Exit 0 = success including an empty plan; 1 = error or abort.

## Workflow

`jj cleanup` fetches before planning unless `--no-fetch`. Review before applying:

```bash
jj cleanup list    # review the plan
jj cleanup         # interactive, or `jj cleanup -y` after the user confirms
jj bookmark list && jj log    # verify
```

Applying deletes the bookmark and abandons its revisions — they leave `jj log` and `all()`, but stay addressable by change/commit id and recoverable with `jj undo` / `jj op restore`. Squash-merged work is already in trunk. **Never pass `-y` before showing the user the plan.** `list`/`--dry-run` change nothing, but may record a snapshot operation for a workspace with uncommitted changes (`--no-workspaces` avoids this).

## Why a bookmark is kept

A bookmark is a candidate only when: it has an associated PR, none of those PRs is open, at least one is in the requested state, and it isn't locked, conflicted, the default branch, or on trunk. Otherwise it reports `Nothing to clean` plus `skipped:` / `warnings:` lists (e.g. `bookmark "x": checked out in a workspace`, `bookmark "x": locked`, `workspace "default": is the primary workspace`).

A PR is associated either by a `PR: #N` trailer in the trailing trailer block of the bookmark's tip commit, or by a PR whose head branch matches the bookmark name and head commit matches the tip. To make a PR recognized:

```bash
jj describe -r <change> -m "feat: add auth

PR: #42"
```

Prose mentions (`PR: #7 was reverted`) are ignored. A tip disagreeing with the PR's recorded head is kept with a mismatch warning. Cleanup also protects a bookmark whose revisions are still held by a kept bookmark or workspace (a shared stack base survives, retried on a later run).

## Locks

`jj cleanup lock <bookmark>...` stores the name in repository-scoped config (`jj-cleanup.locked-bookmarks`) — travels with the repo, applies in every workspace. Use for a merged PR whose branch is still needed locally. `unlock` removes.

## Workspaces

Cleaned only when: clean, not the primary workspace, not the one running cleanup, holds a candidate's revisions, bookmark not locked — otherwise listed as skipped and its commits protected. Forgetting a workspace doesn't delete its directory; `--remove` does, and ignored files there are lost, so it's never the default.

## Notes

- `--state closed` also treats closed-unmerged PRs as cleanable; the default skips them.
- A stack layer whose own PR is still open is kept — clean up after the whole stack merges.
- gh-stack's plumbing is untouched; unstacking is `gh stack unstack` (see `jj-gh-stack`).
- Checked against jj-cleanup 0.1.0 with jj 0.45.1; `--help` output is authoritative.
