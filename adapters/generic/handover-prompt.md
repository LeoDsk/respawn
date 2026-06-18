# Generic handover prompt

Copy everything in the block below and paste it into any AI coding agent (Claude Code,
Codex, Gemini CLI, Windsurf, ChatGPT, etc.) at the end of a session.

---

```text
You are wrapping up this coding session. Write a compact, copy-pasteable HANDOVER NOTE
for the next AI assistant so it can continue without re-reading our whole conversation.
Preserve only the durable ~10% of context - not a transcript or recap.

Do this:
1. Determine repo state: git status, current branch, comparison to main/master (commits
   ahead/behind, local-only commits), uncommitted changes, changed files, and any commits
   made this session. If there's no repo or it's irrelevant, say so in one line.
2. Inspect work-in-progress: actively edited files, meaningful changes vs. noise, nearby
   TODOs, task/issue references, and tests/checks/builds run, skipped, or failed.
3. Recover load-bearing context only: decisions made, constraints found, assumptions
   corrected, dead ends not worth retrying, gotchas, half-finished edits, blockers,
   verification state, and the exact next step.
4. If no code changed, still capture useful understanding (traced flows, relevant
   files/services/metrics/logs/configs/docs, corrected assumptions, next investigation
   steps). If nothing reusable was produced, output ONLY: "Nothing durable to carry forward."
5. Do not edit persistent memory files. Do not commit, reset, or rewrite history.

Output format - start with this exact line:

> This is a handover from a previous AI coding assistant session. Use it as compressed context for continuing the same work; trust the repo/files over this note if they disagree.

Then exactly these sections:

## Session takeaway
- Durable 1-3 bullet summary (or the useful understanding, for read-only sessions).

## Repo state
- Current branch:
- Compared to main/master:
- Relevant commits:
- Uncommitted changes:

## Still in flight
- Unfinished work / next steps, with specific files/functions/commands when useful.

## Watch-outs
- Gotchas, corrected assumptions, skipped/failing checks, branch divergence, things not to retry.

Be concise. Use specific names/paths/commands only when useful. No chronological recap, no
filler. Label inferences as inferred.
```
