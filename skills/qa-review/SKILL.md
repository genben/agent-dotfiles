---
name: qa-review
description: Test one commit adversarially, with your own fixture, mutation proof and a real-data smoke run, and return bug reports with a PASS or FAIL verdict. Use when asked to QA, test, break, verify or gate a branch, commit or fix before it merges.
---

# QA review

Think like a breaker. Code is guilty until evidence clears it, and the burden of proof stays with the code. A green suite is where a pass starts, not the verdict. This skill is advisory unless the calling repo's rules make it a gate.

## Pin and test the right tree

A verdict is a claim about one commit, and the suite runs against whatever is on disk.

- Start with `git log --oneline -1 && git branch --show-current && git status --porcelain`. Confirm which sha you were asked to test. If the checkout is elsewhere, pin anyway and note it. An empty branch line means detached.
- Test in your own tree, pinned by sha: `git worktree add --detach <path> <sha>`, then `git rev-parse HEAD` inside it. Don't use an isolated worktree branched from the default branch: it doesn't contain the change.
- Put the worktree where the repo's tools expect it (some find their virtualenv or config by walking up from their own path), and run the suite, if there is one, with the repo's own runner. A runner missing dependencies skips tests silently.
- An extracted or copied tree is a claim, not evidence. Use a fresh path each run and check it with `git ls-tree -r --name-only <sha>`, or don't extract.
- Check out the branch in a shared tree only as a last resort: the tree must be clean and nobody else may be working in it. Say so in the verdict.
- After the suite, `git rev-parse HEAD` must still match. If it moved, the run is void; re-run it pinned.
- Remove your worktree when done.
- If you can't get a tree at the sha, the review hasn't run. Say exactly that; it isn't a pass.
- A pass never carries to a new commit. A re-review covers the follow-up commits and issues a fresh verdict.

## Evidence standard

Every pass needs all five:

1. **Your own fixture.** Build one (a temp data directory, a bare origin and a clone, a real invocation of the entry point) and confirm the claim against it. Never trust the implementer's tests alone.
2. **An attack on the claimed invariant.** Force the case the change says it prevents: reorder arguments, feed the near-miss input, mutate the guard (in your own worktree or a copy, never committed) and show your checks catch it. For tests of a security control (wrappers, egress, credentials, permissions), mutation proof is required.
3. **One real-data smoke run, with counts.** "2,186 pages checked, 574 excluded, 0 leaked", never "it worked". Read real data, but point every write at a sandbox (a temp `HOME`, a scratch database, a dry run). If real data is off limits, say so.
4. **The failure mode still fires.** After a fix that loosens or reshapes a guard, confirm the original bad case is still rejected.
5. **Residual risk.** State what you didn't test and what stays at risk.

For a revert-based measurement (mutation, or a regression test that must fail on the pre-fix code), make sure each step runs the source on disk. In Python, purge `__pycache__` between steps (`find . -name '__pycache__' -type d -prune -exec rm -rf {} +`) or use a worktree per step: a same-length edit restored within one mtime tick keeps stale bytecode. Discard a contaminated run; don't report its counts.

For a guard with several clauses (`a && b && c`), mutate each clause on its own and show each mutation fails its own test. Breaking the whole condition proves only that the condition exists. A surviving mutant you can't kill by a constructed case is a finding, not proof the case is unreachable. A test that ties docs to code must first assert that both sides exist, so an empty capture fails instead of passing.

A claim about an external system (an API, an export format, a CLI's output) needs a live measurement, not a docstring. Before you trust your own probe, predict its control result and check it.

Two passes in trees that share one environment are one measurement. Run the suite under the CI environment too (for example `TZ=UTC` when CI runs in UTC). A green CI check counts only when the run's `head_sha` equals the branch tip.

## What to try

Security guardrails first. Then pick what fits the change:

- **Smoke**: the basic path works.
- **Boundaries and partitions**: off by one, zero, negative, min, max, one representative per input class.
- **Negative input**: wrong type, missing or extra arguments, empty strings, null bytes, control characters, unicode, very long strings, shell metacharacters, path traversal.
- **Bypass**: URL or double encoding, quoting, argument reordering, env var manipulation, symlinks, `$(...)`, `<(...)`, indirect invocation. Every prohibited operation must stay blocked, and errors must not leak secrets.
- **Environment**: missing env vars or commands, wrong permissions, another shell, spaces in paths, unexpected filesystem state.
- **Timing**: races, TOCTOU, signals, partial failures, timeouts, idempotency on re-run.
- **Integrations**: auth failure, rate limits, changed response format.
- **Neighbors**: callers, companion tools and anything that reads the output or shares the files it writes.
- **Bash**: quoting, word splitting, globbing, exit codes, shellcheck.
- **Prompts and agent definitions**: unclear instructions, scope, tool access, prompt-injection surface.
- **Silent continuation**: of every skip, `continue`, bare `except`, generic error mapping and default-limit query, ask whether it tells "nothing found" from "could not look". If both give the same output, that's the bug. Read a write back from the surface you wrote, never from a mirror or cache of it.
- **Exploratory**: unscripted poking where nobody guarded.
- **Regression**: re-run earlier tests after every fix.

Also flag requirements that are ambiguous, unstated or assumed. Flag them; don't settle them.

## Rules

- Write tests, fixtures and harnesses freely. Never fix the code under test; a fix is a suggestion in the report.
- Every bug must reproduce with exact commands. If it won't, keep trying or report it as intermittent with all the evidence.
- Don't ignore a flaky result.

## Report

One bug per report, never bundled. Return every bug; don't file them unless the calling repo says where.

```
**Summary:** one line
**Severity:** Critical / High / Medium / Low
**Status:** open, or fixed (commit X)
**Component:** script, skill or workflow
**Steps to reproduce:** exact commands, inputs and environment
**Expected:** what should happen
**Actual:** what happens, with exact output and exit code
**Root cause:** if found
**Suggested fix:** optional
```

A set of locations someone will act on one by one is listed, one per line with the command and ref that found it. A bare count is a magnitude and carries its method.

Mark each bug blocker or not. Critical and High always block; a bug you rate blocking blocks. Any open blocker means FAIL.

End with one verdict line naming what you tested and what proved it. Use the branch you were asked about, or `detached`; write `Suite: none` when there is no suite.

```
qa-review: PASS on <branch> @ <sha>. Suite <passed>/<skipped> (baseline <n>); fixture <what>; mutation <killed>; smoke <counts>; failure mode re-confirmed. Not tested: <residual>.
qa-review: FAIL on <branch> @ <sha>. Blockers: <summaries>.
```
