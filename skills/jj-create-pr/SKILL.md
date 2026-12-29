---
name: jj-create-pr
description: Creates GitHub pull requests from Jujutsu changes with AI-generated descriptions. Use when the user wants to create a PR, push changes for review, or open a pull request.
---

# Create GitHub PR from Jujutsu Change

Requires authenticated `jj` and `gh`.

1. **Change**: default `@-` unless the user names one.
2. **Title**: `jj log -r <change> -T description --no-graph | head -1`. If the description is empty, run the Description Check Protocol (see `jj-workflow`) first, then re-extract.
3. **Diff**: `jj diff -r <change> --stat`; drill into `jj diff -r <change> -- <path>` only when needed.
4. **Body**: `## Summary` (one sentence, what and why) + `## Changes` (3–5 bullets). Present tense, focus on impact, group related changes, skip trivial ones.
5. **Push**: check for an existing bookmark: `jj log -r <change> -T 'bookmarks' --no-graph`.
   - None → slugify the title (`"feat: add auth"` → `feat-add-auth`):
     ```bash
     jj bookmark create <slug> -r <change>
     jj git push --bookmark <slug>
     ```
   - Fallback: `jj git push -c <change>` auto-creates a `push-<hash>` bookmark; parse the branch name from output (`Creating bookmark <branch>` / `Add bookmark <branch>`).
6. **Base branch**: `gh repo view --json defaultBranchRef --jq '.defaultBranchRef.name'` (fallback `main`).
7. **Create**:

```bash
gh pr create --base <default_branch> --head <branch> \
  --title "<title>" --body "<body>" --assignee @me
```

Errors: push fails → report and stop. PR already exists → suggest `gh pr view`.
