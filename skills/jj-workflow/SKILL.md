---
name: jj-workflow
description: Guides Claude on using Jujutsu (jj) version control system. Use when working with jj repositories, making commits, syncing changes, or managing version control workflows.
---

# Jujutsu (jj) Workflow

## Hard rules

- Always pass `-m` to avoid the editor: `jj new -m "..."`, `jj describe -r <change> -m "..."`, `jj squash -m "..."`. Bare `jj new`/`describe`/`squash` opens an editor and hangs the agent. `jj split` has no non-interactive mode; use `jj restore --from @- <path>` instead.
- Bounded reads only: `jj diff --stat` (per-file histogram) or `--summary` (file names); `jj log -n 10`; `jj op log --limit 20`. Never bare `jj diff` or unbounded `jj log`. Drill into one file only when the stat line isn't enough: `jj diff -r <change> -- <path>`.
- If commits are signed (`jj config list --include-overridden | grep -i sign`), `jj` may fail in the sandbox — re-run outside it. Unsigned repos need no bypass.

## Concepts

- **Change**: mutable revision, change ID (`kkmpptxz`). **Commit**: immutable snapshot, SHA.
- `@` = working copy change; `@-` = its parent. No staging area — everything is tracked automatically.

## Commands

```bash
# View
jj status                          # conflicts, bookmarks
jj log -n 10                       # bounded history
jj diff --stat                     # what changed, per file
jj show @                          # current change details
jj log -r 'remote_bookmarks()..@'  # not yet on remote

# Create / describe
jj new -m "feat: msg"              # new change with message
jj describe -r @ -m "feat: msg"    # set message on an existing change

# Sync
jj tug                             # fetch + rebase onto latest remote trunk
jj git fetch                       # fetch only
jj git push                        # requires a description; rejects "no description set"
jj git push --bookmark <name>      # push + create remote bookmark + tracking (like git push -u)

# Modify history
jj squash -m "combined message"    # fold change into parent
jj restore --from @- <path>        # remove a file from the current change
jj edit <change-id>                # edit a change in the working copy
jj abandon @                       # discard an experimental change

# Untrack ignored paths (add the ignore rule first; only works for ignored paths)
echo "local-config.json" >> .gitignore
jj file untrack local-config.json
jj file untrack 'glob:dir/**'      # directory contents

# Bookmarks
jj bookmark create <name> -r @
jj bookmark set <name> -r @        # move
jj bookmark list

# Workspaces (like git worktrees, no branch locking; each has its own @)
jj workspace add <path>
jj workspace list
jj workspace forget <name>         # run from another workspace; doesn't delete the directory
jj workspace update-stale
```

## Conventional Commits

`feat:` new feature · `fix:` bug fix · `refactor:` restructure, no behavior change · `perf:` performance · `docs:` docs only · `chore:` deps/config/CI/tooling · `test:` tests only.
Imperative mood, ≤72 chars, no trailing period, capitalize after the colon only for proper nouns.

## Description Check Protocol

Run before every `jj git push` / PR. Push rejects undescribed changes.

**1. Check description** (one call; read the full output — first line = title, rest = body):

```bash
jj log -r <change> -T description --no-graph
```

- Non-empty first line → stop. Never overwrite.
- Blank first line, no body → generate a full description (steps 3–4).
- Blank first line, body exists → generate a title only and prepend it with `--stdin`; never `-m` (it would replace the body):

```bash
printf 'type: title\n\n' | cat - <(jj log -r <change> -T description --no-graph | tail -n +2) | jj describe -r <change> --stdin
```

**2. Pick the change.** Default `@`, but first `jj diff -r @ --stat`: if `@` is empty (a "next task" placeholder), evaluate `@-` instead. **Stop and ask the user** if `@-` has an empty diff, carries a trunk or remote-tracking bookmark (`main`, `master`, `main@origin`), or has neither bookmark nor diff. Even with a non-empty diff, confirm before mutating a revision holding a trunk bookmark.

**3. Analyze** `jj diff -r <change> --stat`. Empty diff → warn the user, generate nothing.

**4. Type** from the diff: docs-only → `docs:`; tests-only → `test:`; else first match in `feat > fix > perf > refactor > chore`.

**5. Apply**: `jj describe -r <change> -m "type: concise imperative description"` (or the `--stdin` case above). For a large diff, summarize the most significant files — don't enumerate every line.

## Recovery

Every operation is logged; nothing is lost:

```bash
jj op log --limit 20
jj undo              # undo last operation
jj op restore <id>   # jump to any past state
```

## vs Git

No staging area · mutable working copy · stable change IDs across rebases · anonymous branches · conflicts recorded as first-class, resolvable later · workspaces without branch locking.
