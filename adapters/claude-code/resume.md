---
description: Resume work from a pasted handover note, verifying it against the live repo first.
allowed-tools: Bash(git:*), Read, Glob, Grep
argument-hint: "[paste the handover note, or leave empty if it's already in the conversation]"
---

I'm resuming work from a previous session. The handover note is below (or already in this
conversation): $ARGUMENTS

Treat the note as useful compressed context - **not** ground truth. Verify it against the
live repo before acting.

## Principles

- **Trust the repo over the handover.** Verify branch, changed files, uncommitted changes,
  and tests before continuing.
- Highlight stale or conflicting details instead of silently following them.
- Ask fewer questions; continue from the best-supported next step.
- No destructive actions (commit/reset/rewrite) without explicit approval.

## Process

1. Read the handover. Identify the task, key prior context, and claimed repo state.
2. Re-check the live repo: current branch, `git status`, diff vs `main`/`master`, changed
   files, uncommitted changes, and test/build status.
3. Compare live state to the note. Detect what changed since it was written (new commits,
   different branch, work already finished, checks that flipped).
4. Call out mismatches and stale assumptions explicitly.
5. Produce a short continuation plan starting with the safest next step.

## Output

```md
## Handover understood
- What this work appears to be about.
- The most important prior context.

## Current repo check
- Current branch:
- Changes since handover:
- Conflicts or stale assumptions:

## Continuation plan
- Next safest step:
- Files/commands to inspect first:
- Checks to run:

## Risks
- Anything that could make the handover unsafe or incomplete.
```

If repo access is unavailable, say so and proceed cautiously from the note, flagging every
unverified assumption.
