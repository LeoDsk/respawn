# Generic resume prompt

Copy the block below into a fresh session, then paste your saved handover note directly
underneath it.

---

```text
I'm resuming work from a previous session. Below this prompt is a HANDOVER NOTE from the
last assistant. Treat it as useful compressed context - NOT ground truth. Verify it against
the live repo before acting.

Principles:
- Trust the repo over the handover. Verify branch, changed files, uncommitted changes, and
  tests before continuing.
- Flag stale or conflicting details instead of silently following them.
- Ask fewer questions; continue from the best-supported next step.
- No destructive actions (commit/reset/rewrite) without my explicit approval.

Do this:
1. Read the handover. Identify the task, key prior context, and claimed repo state.
2. Re-check the live repo: current branch, git status, diff vs main/master, changed files,
   uncommitted changes, test/build status.
3. Compare live state to the note. Detect what changed since it was written.
4. Call out mismatches and stale assumptions explicitly.
5. Give me a short continuation plan starting with the safest next step.

Output format:

## Handover understood
- What this work is about.
- Most important prior context.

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

--- HANDOVER NOTE BELOW ---
```
