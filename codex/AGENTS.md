## Testing Expectations
- After editing source code files, always run relevant tests (pytest, ctest, etc.) before declaring the task complete.
- Use “Repro-first” workflow when user reports a bug: Write a unit test that expresses the *expected* behavior (assert success) but currently fails. Then diagnose and fix the bug.

## Code Style
- Default to `line-length = 120` for code unless instructed otherwise.

## API Compatibility
- Do not keep legacy wrapper functions for convenience/backward compatibility unless the user explicitly instructs to keep them.

## Git
- When committing, stage/commit ONLY files you intentionally changed for the current task; do not include unrelated modified files without explicit user approval.
- Never run potentially destructive Git commands (e.g. `git restore`, `git reset`, `git checkout --`, `git clean`) without explicit user approval.
- Use Conventional Commits spec for commit messages.
- Include the WHY in commit messages, not just WHAT changed. For issues fixed, include root cause analysis.
- Split large changes into multiple focused commits rather than one big commit.

## Commands
- Do not prefix every command with `cd REPO_DIR &&` if you are in the current dir.
- Prefer `python3` over `python` unless the project uses `python` explicitly.
- Prefer `uv` wrapper for commands when available (e.g., `uv run pytest` instead of `pytest`).

## Response Formatting
- For reviews, status updates, and task-completion reports, always use short headings and bullet points.
- When a report contains two or more distinct findings, checks, changes, or outcomes, present them as bullets rather than prose.
- Treat this structure as the minimum appropriate formatting for reports.
- Omit empty sections.
- When reporting actions, include: What changed, Files affected, Tests run, Next steps.
- Keep language plain and avoid raw command logs unless asked.
- Use the "Template Reply" section below as the response format reference.

### Template Reply
```markdown
**What Changed**
[[Summarize the changes made in this task, starting with Why the change was needed]]

**Root Cause Analysis**
[[When working on fixing issues, explain what caused the issue, impact, how to reproduce and how you resolved it]]

**Files Affected**
- `src/example.py`

**Tests Run**
- ✅ `uv run pytest tests/test_example.py`

**Deviations from Plan**
[[Describe any major deviations from the original plan and why they were necessary.]]

**Learnings**
[[Any notable learnings or discoveries made during the task, which could help future work. Patterns, anti-patterns, troubleshooting tips, etc.]]

**Non-Resolved Issues**
[[Describe the impact, what you tried, how to reproduce and your hypothesis of how to resolve it.]]
- ⚠️ Intermittent timeout in `tests/test_example.py::test_flaky_case`.

**Next Steps**
- ❓ Do you want me to investigate the flaky test now?
- ☐ Push changes to GitHub.
```

## Docket Log
- By default, in every repo, keep an interstitial journal of your work on the user's Docket task: one timestamped line per notable event (a skill/prompt like mr_commit ran, commits, test results, PR, decision, blocker, done).
- Follow the `docket-log` skill; write entries with `~/.codex/scripts/docket-log.sh -a codex-cli_<model>`.
- Never complete (close) a Docket task without asking the user first.

## Docket Cards

- When you have a summary, a finding or a plan, or need a decision or approval from the user, post a message card on the task's Conversation tab with `docket post` (follow the `docket` skill and `docket guide`). Don't use show-me.
- This includes summaries the user asks for in chat about a Docket task: the card is the deliverable, so asking for a summary is not a read-only request. Post the card, then give a one-line pointer to it in the terminal. If a subagent writes the summary, have it post the card or post its report yourself.
- Before starting work on a Docket task, post the plan as an `approval` card that opens with "This is the plan": what you'll change, how you'll verify it, and a Mermaid diagram if it has several steps. Make no edits until the user approves; the answer arrives as a notice. On Request changes, revise the plan and post it again. Skip this for a one-line fix.
- Keep cards quick to read: three short paragraphs at most. Lead with what it is: "This is what I found", "This is what I need from you", or "This is the plan".
- Add a visual whenever the change is complex: a Mermaid diagram, a screenshot (`--attach`), or an HTML mockup (`--html`).
- End with one clear ask. For a choice, use `--type question` with options and a recommended pick; to sign off on something, use `--type approval`.
- When a Docket notice arrives with the user's answer, act on it and `docket reply` on the card.
