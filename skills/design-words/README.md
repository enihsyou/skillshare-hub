# design-words

A portable Agent Skill that teaches a coding agent 50 UI design terms - and how to turn vague feedback like "make it modern" or "make it pop" into a precise, buildable spec.

Works with Claude Code, Codex, Cursor, OpenCode, Gemini CLI, GitHub Copilot and any other agent that reads `SKILL.md`.

## What's inside

```
design-words/
└── SKILL.md   # the skill: workflow, vague-to-precise table, reverse lookup, 50-term glossary, guardrails
```

## Install

Copy the `design-words` folder into the skills directory your agent reads. The folder name should match the `name` field in `SKILL.md`.

| Agent | Project scope | Personal scope |
| --- | --- | --- |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `.cursor/skills/` or `.agents/skills/` | `~/.cursor/skills/` or `~/.agents/skills/` |
| OpenCode | `.opencode/skills/` (also reads `.claude/` and `.agents/`) | `~/.config/opencode/skills/` (also `~/.claude/`, `~/.agents/`) |
| Gemini CLI, Copilot, others | `.agents/skills/` | `~/.agents/skills/` |

On Windows, `~` means `%USERPROFILE%`, e.g. `C:\Users\You\.claude\skills\`.

### Universal install (most agents)

`.agents/skills/` is read by Codex, Cursor, OpenCode, Gemini CLI and Copilot:

```powershell
# project scope
New-Item -ItemType Directory -Force .agents\skills | Out-Null
Copy-Item -Recurse design-words .agents\skills\

# personal scope (every project)
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse design-words "$HOME\.agents\skills\"
```

```bash
# macOS / Linux equivalent
mkdir -p .agents/skills && cp -r design-words .agents/skills/
mkdir -p ~/.agents/skills && cp -r design-words ~/.agents/skills/
```

### Claude Code

Claude Code only scans `.claude/skills/` (it does not read `.agents/`):

```powershell
New-Item -ItemType Directory -Force .claude\skills | Out-Null
Copy-Item -Recurse design-words .claude\skills\
```

Or install it for every project in `~/.claude/skills/`.

### OpenCode

```powershell
New-Item -ItemType Directory -Force .opencode\skills | Out-Null
Copy-Item -Recurse design-words .opencode\skills\
```

Or globally in `~/.config/opencode/skills/`.

### Claude app (claude.ai)

Zip the `design-words` folder (keep `SKILL.md` at the root of the zip) and upload it under **Settings → Capabilities → Skills**, if your plan supports custom skills.

### Any other agent

- If it reads `AGENTS.md`, append the body of `SKILL.md` to your `AGENTS.md`.
- Otherwise paste `SKILL.md` into the system prompt or custom instructions.

## Use it

Just describe the task - the agent loads the skill when it matches:

> "Make this landing page feel premium."
> "This dashboard is too busy, clean it up."
> "What's the thing called that slides in from the right?"

Or invoke it explicitly: `/design-words` in Claude Code, `@design-words` in OpenCode, or `$design-words` in Codex.
