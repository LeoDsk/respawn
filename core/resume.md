# resume (canonical spec)

Tool-agnostic source of truth for the `/resume` workflow. Adapters wrap this.

## Purpose

Start a new session from a previous handover note. Treat the note as useful compressed
context - **not** ground truth. Verify the current repo state before continuing, surface
anything stale, and continue from the safest well-supported next step.

## When to use

- A user pastes a handover note into a new session.
- Continuing work from a previous agent or human.
- Restarting after context loss or a context-limit reset.
- Switching tools (e.g. Cursor → Claude Code → Codex).

## Core principles

- **Trust the repo over the handover.** The note is compressed context, not authority.
- Verify branch, changed files, uncommitted changes, and tests before acting.
- Highlight stale or conflicting details rather than silently following them.
- Ask fewer questions; continue from the best-supported next step.
- Avoid destructive actions unless explicitly approved.

## Process

1. **Read the pasted handover.** Identify the intended task, the most important prior
   context, and the claimed repo state.
2. **Re-check the live repo** with fresh commands when possible: current branch,
   `git status`, diff vs `main`/`master`, changed files, uncommitted changes, test/build
   status.
3. **Compare** the live state to the handover. Detect what changed since it was written -
   new commits, different branch, files that moved or were already finished, checks whose
   status flipped.
4. **Call out mismatches and stale assumptions** explicitly.
5. **Produce a short continuation plan**, starting with the safest next step.
6. **Do not blindly act** on handover claims that the repo contradicts.

## Output format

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

## Style rules

- Concise. Verify before asserting. If the repo and note disagree, say so and trust the
  repo.
- If repo access is unavailable, state that and proceed cautiously from the note, flagging
  every unverified assumption.
