# Tool support

Respawn is just markdown prompts, so it can work with any AI coding agent. The table
below tracks how polished each adapter is, and - importantly - which ones we've actually
verified. "Generic" always works as a fallback: paste the prompt from `adapters/generic/`.

| Tool | Adapter | Status | How to use |
| --- | --- | --- | --- |
| Claude Code | `adapters/claude-code/` | **verified** (`/handover` + `/resume`, v2.1.181) | Copy `*.md` into `.claude/commands/` (or `~/.claude/commands/`), then run `/handover` and `/resume`. |
| Cursor | `adapters/cursor/` | **verified** (`/handover` + `/resume`) | Copy `*.md` into `.cursor/commands/`, then run `/handover` and `/resume`. |
| Any prompt-based agent | `adapters/generic/` | **included, not yet verified** | Paste `handover-prompt.md` / `resume-prompt.md` into the chat. |
| Codex | - | planned | Use the generic prompt for now. |
| Gemini CLI | - | planned | Use the generic prompt for now. |

## Cursor

> Status: verified end to end in Cursor. `/handover` produced a correct save file (branch,
> 4 commits ahead, clean tree, the one real remaining task) and `/resume`, fed a deliberately
> stale note, caught every mismatch and trusted the repo over the note.

1. From your project root: `cp path/to/respawn/adapters/cursor/*.md .cursor/commands/`
   (or copy them by hand).
2. Run `/handover` when wrapping up. Copy the output.
3. In a fresh chat, run `/resume` and paste the note beneath it.

The Cursor commands set `disable-model-invocation: true` so they only run when you
explicitly invoke them.

## Claude Code

1. `mkdir -p .claude/commands && cp adapters/claude-code/handover.md adapters/claude-code/resume.md .claude/commands/`
   (or copy to `~/.claude/commands/` to make them global).
2. Run `/handover` when wrapping up.
3. In a new session, run `/resume` and paste the note after it.

Both commands were verified end to end on Claude Code v2.1.181 against a seeded repo:
`/handover` inspects git on its own and fills every section correctly; `/resume`, fed a
deliberately stale note, caught every mismatch and refused to redo finished work. See
`adapters/claude-code/README.md`.

## Generic (everything else)

1. At the end of a session, paste the contents of `adapters/generic/handover-prompt.md`.
2. Save the resulting note.
3. In the new session, paste `adapters/generic/resume-prompt.md`, then the saved note
   directly underneath.

## Contributing an adapter

The bar for marking an adapter **verified**: you've actually run `/handover` and `/resume`
end to end in that tool. Until then it's **included, not yet verified**. PRs that add or
verify an adapter should say which tool/version you tested it on.
