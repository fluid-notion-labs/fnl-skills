---
name: jj-gh-stack
description: Manages GitHub stacked PRs from a Jujutsu (jj) repository with the gh stack CLI. Use when creating, growing, updating, unstacking, or merging a stack of pull requests in a jj repo, when a jj bookmark backs a stacked PR layer, or when gh-stack's git-oriented workflow (init/add/checkout/up/down/rebase/sync) would touch a jj repo.
---

# GitHub stacked PRs from Jujutsu

`gh stack` is git-centric: `init`/`add`/`checkout`/`up`/`down`/`submit`/`push`/`rebase`/`sync` move git branches, run `git rebase`, and keep state in `.git/gh-stack` — behind jj's back. From a jj repo use only the GitHub-facing subcommands. Read `skill://gh-stack` for stack semantics and `link`/`merge`/`unstack` flag reference.

## Model

- One layer = one mutable jj commit on trunk + **one bookmark per layer**.
- `gh stack link a b c` takes branches **bottom to top**, positionally.
- `link` keeps no local state (GitHub holds the stack), so it works from jj. `gh stack view` and argument-less `gh stack merge` fail — jj leaves git HEAD detached. Get status from GraphQL or `gh pr view`.
- `link` never force-pushes; `jj git push` does (with lease). Push rewrites with jj first, then relink.

## Forbidden in a jj repo

| Never run | Why |
|---|---|
| `git add` / `git commit` | No staging area; changes are already in `@`. |
| `gh stack init`/`add`/`checkout` | Create git branches and `.git/gh-stack` state jj doesn't mirror. |
| `gh stack up`/`down`/`top`/`bottom` | Read the absent/stale tracking file. |
| `gh stack rebase`/`sync`/`push`/`submit` | `git rebase` behind jj's back; conflicts are jj's to resolve. Push with `jj git push`. |
| `git checkout` / `git rebase` / `git branch -f` | Same divergence problem. |

## Create a stack

1. Build layers as separate commits, one concern each, bottom = foundational.
2. One bookmark per layer, bottom-up:

```bash
jj bookmark create auth-layer -r <change>
jj git push --bookmark auth-layer --bookmark api-routes   # push + set tracking
```

   (Plain `jj git push -r` refuses to create new remote bookmarks. Don't mix with `jj git push --change`, which auto-creates `push-<changeid>` bookmarks and ignores existing ones — duplicates.)

3. Link bottom-to-top (new PRs created as drafts with chained bases):

```bash
gh stack link auth-layer api-routes
```

4. `link` auto-generates titles and bodies; replace them, then publish:

```bash
gh pr edit <number> --title "<conventional title>" --body-file <file>
gh stack link --open auth-layer api-routes    # drafts -> ready for review
```

## Stack order for `link`

`jj log` is newest-first, so force bottom-to-top:

```bash
jj log -r 'roots(mutable() & ::@)::@' --no-graph --reversed \
  -T 'if(local_bookmarks, local_bookmarks.map(|b| b.name()).join(" ") ++ " ", "")' | xargs gh stack link
```

Verify the printed order names your layers bottom-first. Run from the top of the stack so the revset covers every layer. (zsh doesn't word-split `$(...)`, so pipe through `xargs`.)

## Update existing layers

`jj edit <layer>`, push the whole stack, relink (relinking skips existing PRs and retargets bases):

```bash
jj git push -r 'roots(mutable() & ::@)::@'
gh stack link auth-layer api-routes
```

## Grow at the top

New commit and bookmark on top, then:

```bash
jj git push --bookmark ui-layer
gh stack link auth-layer api-routes ui-layer    # or: gh stack link 7 ui-layer (append delta)
```

## Restructure: unstack, then relink

`gh stack` rejects mid-stack insertion and never reorders or removes. `gh stack unstack <n>` works through the API with no local state, so it's usable from jj.

- **Insert or remove a layer**: `gh stack unstack <n>`, create or `jj abandon -r <change>` the layer, push the stack, `gh stack link` every layer again.
- **Reorder**: unstack first, then push and relink **bottom-up, one layer at a time**. Reordering is destructive: GitHub marks a PR merged the moment its head becomes reachable from its base, and a merged PR can't be reopened. Never bulk-push a reordered still-stacked set.
- **After removal**: `jj git push --deleted` **after** relinking. Deleting the remote branch first also closes the PR stacked above it.

## Merge

```bash
gh stack merge <pr-number> --yes --squash    # merges that PR and everything below it
```

Always pass a PR or stack number — no argument means it resolves from the current git branch, which fails under jj's detached HEAD. Stack number comes from the GitHub stack UI or the GraphQL query below. After a partial merge: `jj git fetch`, rebase surviving layers onto new trunk, relink. Once merged, prune bookmarks with `jj cleanup` (see the `jj-cleanup` skill).

## Status without local tracking

Use GraphQL (read-only `stack` and `stackEntry` on `PullRequest`; `position` 1 is closest to trunk; `stack: null` = not stacked):

```bash
gh api graphql -f query='query($owner:String!,$name:String!,$number:Int!){repository(owner:$owner,name:$name){pullRequest(number:$number){number baseRefName stack{number size baseRefName} stackEntry{position}}}}' \
  -F owner=<owner> -F name=<repo> -F number=<pr-number>
```

## Notes

- Rebase conflicts never reach gh-stack from jj: resolve in jj (`jj status`, edit conflicted files).
- Stacks stay strictly linear, one parent and at most one child. Parallel work goes in separate stacks or workspaces.
- Checked against `gh stack` v0.1.1 and jj 0.45.1; `gh stack <command> --help` is authoritative.
