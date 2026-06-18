# Command design

The full command set Respawn is designed around. Only `/handover` and `/resume` ship
in v1 (specs in `core/`). The rest are designed but not yet shipped - included here so the
shape is clear and contributors can pick one up.

## Shipped

### `/handover` - set the respawn point
End a session safely; compress the durable ~10% of context. See `core/handover.md`.

### `/resume` - respawn and verify
Start from a handover, verify it against the live repo, produce a safe continuation plan.
See `core/resume.md`.

## Planned

### `/checkpoint` - save before the boss fight
A lightweight checkpoint *mid-session*, before risky or context-heavy work (large refactor,
many-file change, risky migration, task switch, speculative approach, or before
compacting/clearing context). Differs from `/handover`: that ends a session; this preserves
state inside an active one.

```md
## Checkpoint
- Current task:
- Current branch:
- Current WIP:
- Important files:
- Current assumption:
- Planned next action:
- Recovery note:
- Checks to rerun after:
```

### `/debrief` - capture understanding from an investigation
Understanding-oriented (vs. `/handover`, which is continuation-oriented). Use after a
read-only or investigation-heavy session: traced a bug without fixing it, explained a
subsystem, found relevant files/metrics/logs/dashboards/owners, or hit important dead ends.

```md
## Investigation takeaway
- What was learned:
- Current best hypothesis:
- Evidence:
- Relevant files/services/logs/metrics:
- Dead ends:
- Next investigation steps:
- Unresolved questions:
```

### `/verify-handoff` - is this note still current?
Check a pasted handover against the live repo and classify reliability: `looks current`,
`partially stale`, `likely stale`, or `unsafe to trust without deeper inspection`.

```md
## Handoff verification
- Reliability:
- Matches:
- Mismatches:
- Current repo state:
- Safe assumptions:
- Unsafe assumptions:
- Recommended next step:
```

### `/status` - "where are we?"
A compact progress summary without the formal handover framing, for mid-session check-ins.

```md
## Status
- Goal:
- Done:
- In progress:
- Blocked/risky:
- Checks:
- Next:
```

### `/abort-note` - stop safely and preserve the lesson
Capture recovery instructions when an approach should be stopped or reverted: what was
attempted, why to stop, affected files, what's salvageable, and a safer next approach.

```md
## Abort note
- Attempted approach:
- Why it should stop:
- Affected files:
- What may be salvageable:
- What should be reverted or reviewed:
- Lesson learned:
- Safer next approach:
```

## Roadmap

- **v1 (now):** `/handover`, `/resume`; Cursor (verified) + Claude Code (verified v2.1.181)
  adapters, generic adapter (included); examples; docs.
- **v2:** `/checkpoint`, `/debrief`, `/verify-handoff`; more examples.
- **v3:** `/status`, `/abort-note`; Codex / Gemini adapters once tested.
- **v4 (only if there's demand):** install script, docs site, demo GIFs, community examples.
