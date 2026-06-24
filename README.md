# bs-skills

Shared [Claude Code](https://claude.com/claude-code) agent skills.

## Skills

- **branch-summary** — Analyze the current git branch's changes versus its base and produce a concise title + description suitable for a squash-merge commit message.

## Installing a skill

Copy a skill directory into your Claude skills folder:

```bash
cp -r branch-summary ~/.claude/skills/
```

## Using these outside Claude Code

The `SKILL.md` format (auto-discovery and the `/branch-summary` slash command) is read natively by Anthropic's tooling — Claude Code (CLI, desktop, web, IDE extensions), the Claude Agent SDK, and Claude.ai Skills. Drop a skill folder in `~/.claude/skills/` (or a project's `.claude/skills/`) and it's picked up automatically.

Other agents (Cursor, Cline, Windsurf, Copilot, etc.) do **not** read `SKILL.md` natively — they won't auto-load it or honor the slash command. But each skill here is plain-markdown instructions, so you can still use the content by hand: paste the body of a `SKILL.md` into the agent's rules/system prompt (e.g. Cursor `.cursorrules`, a Cline custom instruction) or directly into the chat and tell it to follow the steps.

Note: `branch-summary`'s `## Notes` section assumes `master` as the default branch and a `PLATFORM-` ticket convention — adjust those for your own repo.
