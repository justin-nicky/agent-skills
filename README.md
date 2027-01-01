# agent-skills

A collection of [Agent Skills](https://agentskills.io) that work in any tool supporting the open SKILL.md format (Claude, Claude Code, Codex, Cursor, Copilot, OpenCode and others).

## Skills

| Skill | What it does |
|---|---|
| [port-workflow](skills/port-workflow/SKILL.md) | Moves a recurring bot workflow between AI tools without losing state, leaving old schedules running, or missing features. Can standardise it first (shared state store, blueprint and SOP) so you can switch back and forth. |

## Install

With the [Skills CLI](https://www.npmjs.com/package/skills):

```bash
npx skills add justin-nicky/agent-skills --skill port-workflow -g
```

Or by hand: copy `skills/port-workflow/` into your tool's skills folder, for example `~/.claude/skills/` for Claude Code.

In Claude (claude.ai or the apps), upload the skill from your settings.

## Tools without skill support

Paste everything in `SKILL.md` below the `---` frontmatter as a normal prompt, then say what you want, for example "port my diet and workout tracker".

## License

MIT
