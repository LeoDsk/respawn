# handover (canonical spec)

This is the tool-agnostic source of truth for the `/handover` workflow. Adapters in
`adapters/` wrap this for specific tools, but the behavior they describe is here.

## Purpose

Use at the end of a long AI coding session, before starting a fresh session in the same
repo or related work. Produce a compact, high-signal handover note that lets the next
assistant continue safely **without re-reading the entire conversation**.

This is not a daily log, project journal, or chronological recap. Preserve only the
context the next session actually needs to continue the work or reuse the understanding
gained.

## Session types

A session may be code-changing, read-only / explanation-only, investigation-heavy,
planning-heavy, or mixed. Do **not** assume "no repo changes" means "nothing durable to
carry forward."

## Process

### 1. Determine current repo state

Inspect (or approximate, if commands aren't available):

- `git status`, current branch
- default integration branch, preferring `main`, then `master`, unless told otherwise
- comparison to `main` / `master`: commits ahead/behind, local-only commits
- uncommitted changes, changed files
- divergence or merge/rebase risk
- recent commits made during this session, if inferable

If there's no repo, repo access is unavailable, or the session wasn't repo-centered, say
so in one line and continue from session context.

### 2. Inspect work-in-progress

Identify:

- files actively edited
- meaningful uncommitted changes vs. generated / noisy / accidental changes
- nearby TODOs, task files, issue references, planning notes
- tests / checks / builds / deploys that were run, skipped, or failed

Separate meaningful project state from execution noise.

### 3. Recover load-bearing session context

Capture only what the next assistant can't reliably infer from the repo alone:

- decisions made
- constraints discovered
- assumptions corrected
- approaches tried and abandoned - only if retrying would waste time
- footguns / gotchas
- half-finished edits
- unresolved blockers
- verification state
- exact next step, if obvious

Preserve only the most important ~10% of session information. No command transcripts,
failed-attempt blow-by-blow, or step-by-step history unless it reveals a durable
watch-out.

### 4. Handle read-only / explanation-only sessions

If no meaningful code changed, do not conclude there's nothing to carry forward. Check
for useful continuation context: a traced data/control flow; relevant
files/services/dashboards/metrics/logs/configs/docs; corrected assumptions; domain
terminology; dead ends not to retry; likely next investigation steps; unresolved
ambiguity.

If the session produced reusable understanding, output a handover focused on that. If it
was read-only **and** produced nothing reusable, print only:

```md
Nothing durable to carry forward.
```

Don't make "no code changes" the headline unless repo state matters to the next session.

### 5. Handle persistent notes carefully

Do **not** update persistent memory by default (`CLAUDE.md`, `AGENTS.md`, `TODO.md`,
`TASKS.md`, `docs/notes.md`, etc.). Only update them if the information is durable beyond
this handover. If unsure, put it in the handover instead. If a persistent-notes edit
would be useful but non-obvious, propose the exact edit before making it.

### 6. Handle commits safely

If uncommitted changes exist, classify them: ready-to-commit, work-in-progress,
generated/noisy, needs-review. If some look ready, summarize what would be committed and
suggest commit messages - then ask. **Never** commit, stage, discard, reset, or rewrite
history without explicit approval.

## Output format

Start with this exact preamble:

```md
> This is a handover from a previous AI coding assistant session. Use it as compressed context for continuing the same work; trust the repo/files over this note if they disagree.
```

Then exactly these sections:

```md
## Session takeaway
- The durable 1-3 bullet summary of what the next session should know.
- For read-only / explanation sessions, summarize the useful understanding instead of repo changes.

## Repo state
- Current branch:
- Compared to main/master:
- Relevant commits:
- Uncommitted changes:
- If repo state is unavailable or irrelevant, say so in one short line.

## Still in flight
- Unfinished work, unresolved investigation threads, or likely next steps.
- Include relevant files, functions, services, metrics, dashboards, logs, commands, or queries when useful.
- Include uncommitted changes or local-only commits that matter.

## Watch-outs
- Gotchas, surprising state, broken/corrected assumptions, skipped/failing checks, branch divergence, or things not to retry.
```

If there's genuinely nothing reusable, print only `Nothing durable to carry forward.`

## Style rules

- Self-contained enough to paste as the first message in a fresh chat.
- Preserve only the most important ~10% of context. Concise bullets.
- Prefer specific file paths, branch/function/service/metric/test names, commands, and
  queries - only when directly useful.
- No chronological recap. No generic encouragement or filler.
- Don't invent certainty. Label inferences as inferred.
