---
name: ai-project-setup
description: Convert an existing project to the Claude Code project anatomy format. Use when the user wants to "set up claude code", "add claude to my project", "scaffold claude structure", "create CLAUDE.md", "add skills to project", "add hooks", "set up project for claude", "convert project for claude code", or "initialize claude code project".
---

# Project Anatomy Skill

Converts existing projects to the Claude Code project anatomy format with 5 layers:

1. **CLAUDE.md** - Repo memory (purpose, map, rules)
2. **.claude/skills/** - Reusable expert modes
3. **.claude/hooks/** - Automated guardrails
4. **docs/** - Progressive context
5. **Local CLAUDE.md** - Critical module context

## Execution Steps

### Phase 1: Discover

Analyze the existing project to understand its shape before generating anything.

1. **Identify the stack**: Read `package.json`, `requirements.txt`, `go.mod`, `Cargo.toml`, `Gemfile`, `pyproject.toml`, `pom.xml`, `build.gradle`, or equivalent. Note language, framework, and key dependencies.

2. **Map the structure**: Run `ls` on the root and first two directory levels. Identify:
   - Entry points (src/, app/, lib/, cmd/)
   - Config files (env, CI, docker, infra)
   - Test directories
   - Documentation that already exists

3. **Find complexity hotspots**: Look for directories that have:
   - Auth/security logic
   - Database/persistence layers
   - Payment/billing code
   - Infrastructure/deployment config
   - Shared utilities with many importers
   These are candidates for local CLAUDE.md files.

4. **Detect existing patterns**: Check for:
   - Existing CLAUDE.md or .claude/ directory
   - Linting/formatting config (eslint, prettier, ruff, black, gofmt)
   - CI/CD pipelines (.github/workflows, .gitlab-ci, Jenkinsfile)
   - Test frameworks and conventions
   - Commit conventions (conventional commits, etc.)

5. **Present findings**: Show the user a summary of what was discovered and propose the plan before writing anything. Format:

```
## Project Analysis

**Stack**: [language] + [framework] + [key deps]
**Structure**: [brief layout description]
**Existing Claude config**: [yes/no, what exists]

## Proposed Changes

### CLAUDE.md (root)
- Purpose: [derived from package.json description or README]
- Repo map: [top-level structure]
- Rules: [derived from linting, CI, conventions found]

### .claude/hooks/ (if applicable)
- [hook]: [trigger and action]

### docs/ (if applicable)
- [what to scaffold or reference]

### Local CLAUDE.md candidates
- [path]: [why it needs local context]

Proceed?
```

### Phase 2: Generate CLAUDE.md

Write a concise root CLAUDE.md. It must stay short. Target: 30-80 lines.

Structure:

```markdown
# [Project Name]

[One sentence: what this system does and why it exists.]

## Repo Map

[Brief directory layout with purpose of each top-level dir. Use a simple list, not a tree diagram.]

## Rules

[Key constraints Claude must follow when working in this repo. Derived from:]
- Linting/formatting config (e.g., "Run `npm run lint` before committing")
- Test requirements (e.g., "All PRs must include tests")
- CI expectations
- Architectural constraints (e.g., "No direct database queries outside src/db/")
- Dependency policy (e.g., "Do not add new dependencies without discussion")

## Commands

[Common dev commands. Only include what exists.]
- `[command]` - [what it does]
```

**Rules for CLAUDE.md generation**:
- Do NOT pad with generic advice. Every line must be specific to THIS project.
- Do NOT include information Claude can derive by reading code (like "this is a React app" when package.json says so).
- DO include non-obvious constraints, gotchas, and project-specific rules.
- If a README already exists with good context, reference it rather than duplicating.

### Phase 3: Generate .claude/ Structure

#### hooks/ (settings.json)

Only propose hooks for things that MUST happen automatically. Map to the project's existing tooling:

| Detected Tool | Hook Candidate |
|--------------|----------------|
| prettier/eslint/biome | Format after file edit |
| pytest/jest/vitest | Run related tests after core changes |
| typecheck (tsc, mypy, pyright) | Type check after edits |
| Protected dirs (auth, billing, migrations) | Block or warn on edits |

Generate a `settings.json` snippet the user can add. Do NOT create hooks for things that don't have existing tooling.

#### skills/

Only scaffold skills if there are clear repeatable workflows in the project. Common candidates:

| Project Signal | Skill Candidate |
|---------------|-----------------|
| PR template exists | Code review checklist skill |
| Release process documented | Release procedure skill |
| Complex debugging patterns | Debugging playbook skill |
| Data migration scripts | Migration workflow skill |

For each skill, create a minimal SKILL.md with:
- name and description in frontmatter
- Step-by-step instructions for the workflow
- Any commands or checks involved

Do NOT create generic skills. Only create skills backed by evidence from the project.

### Phase 4: Generate docs/ Scaffolding

Only if the project lacks documentation structure. Check first:
- Does `docs/` already exist with content? Skip.
- Does the README cover architecture? Reference it instead.

If scaffolding is needed, create minimal placeholder files:

- `docs/architecture.md` - Only if no architecture docs exist anywhere
- `docs/adr/` - Only if the team uses ADRs (check for existing ones)

Each placeholder should contain a brief template, not filler content.

### Phase 5: Generate Local CLAUDE.md Files

For each complexity hotspot identified in Phase 1, generate a local CLAUDE.md only if:
- The directory has non-obvious constraints
- There are gotchas that aren't captured by tests or linting
- The code interacts with external systems in tricky ways

Template for local CLAUDE.md:

```markdown
# [Module Name]

[One sentence: what this module does.]

## Constraints

- [Specific constraint or gotcha]
- [Why this exists / what breaks if violated]

## Key Files

- `[file]` - [what it does, if not obvious from name]
```

Keep local CLAUDE.md files to 10-30 lines. They exist to prevent mistakes, not to document everything.

## Important Guidelines

- **Ask before writing**: Always present the plan and get confirmation before creating files.
- **Minimal viable structure**: Start small. The user can always add more later. An empty skills/ directory is worse than no skills/ directory.
- **Don't duplicate**: If info exists in README, package.json, or CI config, reference it. Don't copy it into CLAUDE.md.
- **Respect existing structure**: If .claude/ or CLAUDE.md already exists, propose updates rather than replacements.
- **Be specific**: Generic advice like "write clean code" has no place in any of these files. Every line should be actionable and specific to the project.
