<div align="center">

# Respawn

### Respawn your AI coding agent where it left off.

_You spent an hour getting your agent up to speed on your repo. Now it's losing the thread - forgetting what you told it, contradicting itself, undoing its own work._

`Native /handover + /resume` · `verified in Cursor & Claude Code` · `paste-in prompt for any other agent` · `MIT`

</div>

---

You know the feeling. The agent finally *got it* - the weird auth flow, the test that always
fails, the refactor you're halfway through - and then it slowly lost the plot. So you do the
only thing that works: open a fresh chat. But the new agent walks in with total amnesia. It
re-reads everything, re-asks what you already answered, and sometimes re-breaks what you
already fixed. (Same story when you switch tools, or hit a context limit.)

Respawn is the checkpoint for that moment.

> **`/handover`** sets the respawn point.
> **`/resume`** brings the next session back there - and checks it against reality before trusting it.

No install, no dependencies, no account. It's just two markdown prompts.

## Before / after

**Without a respawn point**, a fresh session starts from zero:

```text
you:   continue the auth migration
agent: I don't see any auth migration in progress. Can you tell me what you're
       trying to do? Which files are involved? What have you tried so far?
```

**With Respawn**, you paste one note and `/resume`:

```text
agent: Resuming the cookie→JWT migration on feat/jwt-auth. The note says the
       frontend wiring is still pending - but I see 2 commits since it was written
       that already wired useAuth.ts. Verifying those instead of redoing them.
       Heads up: don't re-add the csrf middleware, it was removed on purpose.
```

The difference is one note that costs you nothing to write.

## How it works

Think checkpoint / respawn:

```text
/handover   →  set a respawn point   (the durable 10% of the session, not a transcript)
/resume     →  respawn there         (then VERIFY it against the live repo before acting)
```

The respawn point is plain markdown you paste into the next session. The one rule that makes
it safe: **`/resume` trusts the repo over the note.** A stale respawn point can't quietly
break your project - `/resume` re-checks branch, diff, and tests and tells you what's changed.

## What a respawn point looks like

```md
> This is a handover from a previous AI coding assistant session. Use it as
> compressed context for continuing the same work; trust the repo/files over
> this note if they disagree.

## Session takeaway
- Migrating auth from session cookies to JWT. Backend done, frontend not wired.

## Repo state
- Current branch: feat/jwt-auth (3 commits ahead of main)
- Uncommitted changes: src/api/auth.ts (WIP refresh-token endpoint)

## Still in flight
- Wire useAuth() to read the new token; login form still posts to /session.
- Next step: replace the cookie read in src/hooks/useAuth.ts:42.

## Watch-outs
- Don't re-add the csrf middleware - removed on purpose, JWT doesn't need it.
- `npm test` has 2 known-failing legacy session tests; ignore those two only.
```

More in [examples/](examples/) - including the read-only **investigation** case (no code
changed, but plenty worth saving).

## Install

The most effort Respawn will ever ask of you.

### Claude Code

Native slash commands. Both verified end to end on Claude Code v2.1.181:

```bash
mkdir -p .claude/commands && cp respawn/adapters/claude-code/handover.md respawn/adapters/claude-code/resume.md .claude/commands/
```

Run `/handover` and `/resume`.

### Cursor

Native slash commands, verified end to end in Cursor:

```bash
cp respawn/adapters/cursor/*.md .cursor/commands/
```

Run `/handover` to save, `/resume` to load.

### Everything else (Codex, Gemini CLI…)

Paste the prompt from `adapters/generic/handover-prompt.md` when wrapping up. In the new
session, paste `adapters/generic/resume-prompt.md` followed by your saved note. That's it.

See [docs/tool-support.md](docs/tool-support.md) for per-tool notes.

## Commands

| Command | What it does |
| --- | --- |
| `/handover` | Write a compact save file at the end of a session. |
| `/resume` | Load a save file, verify it against the live repo, and plan the next safe step. |

## Why it works

- **It saves the 10% that's load-bearing**, not a chat transcript. No logs, no recap.
- **It distrusts itself.** `/resume` re-checks the repo before acting, so a stale save can't break things.
- **It's portable.** One canonical spec, thin adapters. Save in one tool, load in another - the note is plain markdown.
- **It never does anything destructive** - no commits, resets, or history rewrites without asking.

## Repo layout

```
core/        canonical, tool-agnostic spec for each command
adapters/    thin per-tool wrappers (claude-code/, cursor/, generic/)
examples/    real handover notes for different session types
docs/        command design, design principles, tool support
```

## FAQ

**Does it need a config file, account, or package?**
No. It's markdown. Copy two files or paste two prompts.

**Isn't this just "summarize the session"?**
A summary is a recap. A save file is the ~10% the next agent *can't* infer from the repo -
the dead ends, the deliberate weird choices, the exact next step - plus a `/resume` that
verifies it. A recap quietly lies when the repo moves on; `/resume` catches it.

**What if the save file is out of date?**
That's the point of `/resume`. It re-checks the live repo and flags what's stale instead of
trusting the note. The repo always wins.

**Will it commit or reset my code?**
Never, not without you explicitly approving it.

## License

MIT. The shortest license that works.
