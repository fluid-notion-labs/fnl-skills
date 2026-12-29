---
name: jj-update-pr
description: Updates existing GitHub pull request descriptions with AI-generated content based on the current diff. Use when the user wants to update a PR description, refresh PR content, or sync PR with latest changes.
---

# Update GitHub PR Description

Requires authenticated `jj` and `gh`.

1. **Change**: default `@-` unless the user names one.
2. **Branch**: `jj log -r <change> -T 'bookmarks' --no-graph`. No bookmark → ask the user for the PR number.
3. **PR exists?** `gh pr view <branch>`. Missing → use the `jj-create-pr` workflow instead.
4. **Title**: `jj log -r <change> -T description --no-graph | head -1`. If the description is empty, run the Description Check Protocol (see `jj-workflow`) first, then re-extract.
5. **Diff**: `jj diff -r <change> --stat`.
6. **Body**: same format as `jj-create-pr` — `## Summary` + `## Changes`.
7. **Update**:

```bash
gh pr edit <branch> --title "<title>" --body "<body>"   # or --body only
```

Errors: update fails → show the error, check state with `gh pr view`.
