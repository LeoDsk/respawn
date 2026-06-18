---
name: handover
description: Produce a compact, high-signal handover note at the end of an AI coding assistant session so a fresh session can continue safely without re-reading the whole conversation. Use when wrapping up a session or when the user runs /handover.
disable-model-invocation: true
---

# handover

Produce a compact, copy-pasteable handover note for the next AI coding assistant session,
so it can continue without re-reading this conversation. Preserve only the durable ~10% of
context - not a chat log or recap.

## Process

1. **Repo state.** Inspect `git status`, current branch, and compare to the default
   integration branch (prefer `main`, then `master`): commits ahead/behind, local-only
   commits, uncommitted changes, changed files, merge/rebase risk, and commits made this
   session. If there's no repo or it's irrelevant, say so in one line.
2. **Work-in-progress.** Identify actively edited files, meaningful uncommitted changes vs.
   generated/noisy ones, nearby TODOs, task/issue references, and tests/checks/builds that
   were run, skipped, or failed.
3. **Load-bearing context.** Capture only what can't be inferred from the repo: decisions
   made, constraints discovered, assumptions corrected, dead ends not worth retrying,
   gotchas, half-finished edits, blockers, verification state, and the exact next step.
4. **Read-only sessions.** If no code changed, still capture useful understanding (traced
   flows, relevant files/services/metrics/logs/configs/docs, corrected assumptions, dead
   ends, next investigation steps). If nothing reusable was produced, print only
   `Nothing durable to carry forward.`
5. **Persistent notes.** Don't edit `CLAUDE.md`, `AGENTS.md`, `TODO.md`, etc. by default;
   if a note would be durably useful, propose the exact edit first.
6. **Commits.** Classify uncommitted changes (ready / WIP / noisy / needs-review). If some
   look ready, suggest commit messages and ask. Never commit, reset, or rewrite history
   without explicit approval.

## Output

Start with this exact preamble:

```md
> This is a handover from a previous AI coding assistant session. Use it as compressed context for continuing the same work; trust the repo/files over this note if they disagree.
```

Then exactly these sections:

```md
## Session takeaway
- Durable 1-3 bullet summary of what the next session should know (or the useful understanding, for read-only sessions).

## Repo state
- Current branch:
- Compared to main/master:
- Relevant commits:
- Uncommitted changes:

## Still in flight
- Unfinished work, unresolved threads, or likely next steps, with specific files/functions/commands when useful.

## Watch-outs
- Gotchas, surprising state, corrected assumptions, skipped/failing checks, branch divergence, or things not to retry.
```

If there's genuinely nothing reusable, print only `Nothing durable to carry forward.`

## Style

Concise bullets. Specific names/paths/commands only when useful. No chronological recap, no
filler. Label inferences as inferred. Self-contained enough to paste as the first message
in a fresh chat.
