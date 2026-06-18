# Claude Code adapter

Native slash commands for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## Install

Copy the commands into your project (or make them global):

```bash
# project-scoped
mkdir -p .claude/commands && cp adapters/claude-code/handover.md adapters/claude-code/resume.md .claude/commands/

# or global, available in every repo
mkdir -p ~/.claude/commands && cp adapters/claude-code/handover.md adapters/claude-code/resume.md ~/.claude/commands/
```

Then in a Claude Code session:

- `/handover` - write a save file at the end of a session.
- `/resume` - load a save file (paste it after the command) and verify it against the repo.

## Status

Both commands are **tested** - verified end to end against a seeded repo.

- `/handover` - inspects git on its own (branch, commits ahead of `main`, uncommitted WIP),
  fills every section correctly, and respects the format and safety rules.
- `/resume` - fed a deliberately **stale** handover note against a repo that had moved on, it
  caught every mismatch (wrong commit count, WIP actually committed, the note's "next step"
  already done), refused to redo finished work, and planned from the safest next step. It
  trusted the repo over the note throughout.

Tested with Claude Code v2.1.181.
