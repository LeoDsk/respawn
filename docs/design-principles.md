# Design principles

The rules that keep Respawn small, sharp, and trustworthy.

## 1. Save the 10%, not the transcript

A handover is the load-bearing context a fresh session can't infer from the repo - not a
chat log or a chronological recap. If it reads like a diary, it's wrong.

## 2. The repo is ground truth; the note is a hint

`/resume` always verifies the note against the live repo and trusts the repo when they
disagree. A handover that quietly outranks reality is a footgun, not a feature. Stale notes
must be *caught*, not obeyed.

## 3. Never do anything destructive without asking

No commits, staging, resets, discards, or history rewrites without explicit approval. No
silent edits to persistent memory files (`CLAUDE.md`, `AGENTS.md`, `TODO.md`, …).

## 4. Read-only sessions still produce handovers

"No code changed" ≠ "nothing to carry forward." Traced flows, corrected assumptions, and
dead ends are durable. Only a session that produced *zero* reusable understanding should
emit `Nothing durable to carry forward.`

## 5. One canonical spec, thin adapters

`core/` is the single source of truth. Adapters are thin wrappers for a specific tool. We
do not maintain seven divergent copies of the same prompt - that's how skills rot.

## 6. Portable by default

A handover written in Cursor should resume cleanly in Claude Code or Codex. The note format
is plain markdown with stable section headings, deliberately tool-agnostic.

## 7. Ship few things, well

Two great commands beat seven mediocre ones. New commands and adapters stay marked
experimental until they've actually been used. No infrastructure (packages, install
scripts, CI, benchmarks) until there's something real to support.

## 8. Honesty over hype

Mark untested adapters experimental. Don't claim stability we haven't earned. Don't invent
certainty in a handover - label inferences as inferred.
