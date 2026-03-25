# Claude Code Skills

Reusable skills for Claude Code projects.

## Skills

| Skill | Description |
|-------|-------------|
| [ai-project-setup](./ai-project-setup/) | Convert an existing project to the Claude Code project anatomy format (CLAUDE.md, hooks, skills, docs, local context files) |

## Installation

### Option 1: Symlink (recommended for development)

Symlink the skill into your project's `.claude/skills/` directory. Changes you make here are immediately available in the target project.

```bash
# From your target project root
mkdir -p .claude/skills
ln -s /Users/rodcul/dev/claude/skills/ai-project-setup .claude/skills/ai-project-setup
```

### Option 2: Copy

Copy the skill directory into your project. Use this when you want a frozen snapshot.

```bash
# From your target project root
mkdir -p .claude/skills
cp -r /Users/rodcul/dev/claude/skills/ai-project-setup .claude/skills/ai-project-setup
```

### Option 3: Install globally

Symlink into your personal Claude config so the skill is available in every project.

```bash
mkdir -p ~/.claude/skills
ln -s /Users/rodcul/dev/claude/skills/ai-project-setup ~/.claude/skills/ai-project-setup
```

## Development

Skills in this repo are the source of truth. To develop a skill:

1. Edit the skill's `SKILL.md` directly in this repo
2. If you symlinked (Option 1 or 3), changes take effect immediately
3. Test by invoking the skill in a target project
