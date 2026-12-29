---
name: prime-agent-tests
description: Prime Agent house test rules (equality, readiness, regression, verifiers, isolation). Use when writing or reviewing tests in the prime-agent workspace.
---

# Prime Agent Test Rules

**Source of truth:** `/data/projects/explorations/vendor/prime-agent/AGENTS.md` — Tests section

## Core Principles

| Rule | Detail |
|---|---|
| Equality | Prefer whole-object equality over field-by-field checks |
| Static values | Do not add tests for statically defined values |
| Removed logic | Do not add negative tests for logic that was removed |
| Regressions | Bug fixes need a failing-without-fix regression test |
| Readiness | Tests WAIT ON OBSERVABLE READINESS — no fixed sleeps, no retry-to-green loops |
| Isolation | Isolated ports and temporary paths; restore shared state |
| Verifiers | Verifiers over self-assessment: differential tests vs TS binary, golden corpora replay, tmux user-level tests |

## Merge Gate Requirement

- No lane merges without its verifier passing (rerun by reviewer where feasible)
- Run focused tests when changing their behavior
