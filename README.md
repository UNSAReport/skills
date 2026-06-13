# UNSAReport Skills

Agent skills for the [UNSAReport](https://github.com/UNSAReport/UNSAReport) CLI tool.

## Installation

```bash
npx skills add UNSAReport/skills
```

Or install a specific skill:

```bash
npx skills add UNSAReport/skills --skill unsarep
```

## Available Skills

| Skill | Description |
|-------|-------------|
| [unsarep](./skills/unsarep/) | Manage and automate laboratory reports using the UNSAReport CLI |

## Usage

After installation, the skill is automatically available to your coding agent. The skill provides guidance on:

- Initializing and updating lab report projects
- Writing reports with Typst
- Capturing terminal output
- Preparing submissions

## Supported Agents

These skills are compatible with:

- OpenCode
- Claude Code
- Cursor
- Codex
- And [67+ more agents](https://github.com/vercel-labs/skills#supported-agents)

## Development

### Creating a New Skill

1. Create a directory under `skills/`
2. Add a `SKILL.md` file with YAML frontmatter:

```markdown
---
name: skill-name
description: What this skill does
---

# Skill Title

Instructions for the agent...
```

3. Test installation: `npx skills add ./skills/skill-name`

### Skill Format

Skills follow the [Agent Skills specification](https://agentskills.io):

- Must have `SKILL.md` with `name` and `description` in frontmatter
- Name should be lowercase with hyphens
- Description should explain when to use the skill

## License

MIT
