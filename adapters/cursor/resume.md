---
name: resume
description: Resume work from a pasted handover note. Verify the note against the live repo, flag anything stale, and produce a safe continuation plan. Use when starting a session from a previous handover or when the user runs /resume.
disable-model-invocation: true
---

# resume

The user is starting a new session from a handover note (likely pasted into this chat or an
attached file). Treat the note as useful compressed context - **not** ground truth. Verify
it against the live repo before acting.

## Principles

- **Trust the repo over the handover.** Verify branch, changed files, uncommitted changes,
  and tests before continuing.
- Highlight stale or conflicting details instead of silently following them.
- Ask fewer questions; continue from the best-supported next step.
- Avoid destructive actions unless explicitly approved.

## Process

1. Read the pasted handover. Identify the intended task, key prior context, and claimed
   repo state.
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
