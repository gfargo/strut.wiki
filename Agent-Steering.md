# Agent Steering & Skills

strut ships with AI agent context — steering docs and operational skills — that help coding assistants understand the project and execute strut workflows correctly. These work with any agent that supports context files: Kiro, Claude Code, Cursor, Windsurf, Copilot, Zed, Cline, and others.

## Two Types of Context

### Steering (always-on)

Steering files provide background context that's always available to the agent. They describe conventions, architecture, and patterns the agent should follow.

Located in `.kiro/steering/`:

| File | What it provides |
|------|-----------------|
| `code-conventions.md` | Shell module standards, function naming, error handling, testing patterns |
| `stack-management.md` | CLI usage, core concepts, essential commands, service profiles |
| `development-workflow.md` | Development workflow patterns for contributing to strut |

Steering files use frontmatter to control when they're loaded:
- `inclusion: auto` — always included (stack-management, development-workflow)
- `inclusion: fileMatch` with `fileMatchPattern` — included when matching files are open (code-conventions loads when editing `lib/*.sh` or `tests/*.bats`)

### Skills (on-demand)

Skills are step-by-step procedural workflows for specific operational domains. They're invoked when the agent needs to perform a task.

Located in `.kiro/skills/`:

| Skill | Use when |
|-------|----------|
| `vps-deployment` | Deploying to production, releasing, stopping containers |
| `vps-debugging` | Diagnosing production issues, viewing logs, checking status |
| `database-backups` | Backing up data, restoring, syncing environments |
| `key-rotation` | Rotating credentials, security incidents, offboarding |
| `stack-validation` | Creating new stacks, auditing existing ones |
| `drift-detection` | Checking for unauthorized VPS changes, auto-fix |
| `monitoring-setup` | Deploying Prometheus/Grafana, configuring alerts |
| `domain-ssl` | Setting up domains, obtaining/renewing SSL certs |
| `vps-audit-migration` | Onboarding a new VPS, discovering containers |

Each skill is a `SKILL.md` file with a YAML frontmatter header (name, description) and markdown body with commands, examples, and troubleshooting.

## Installing Agent Context

### During strut installation

The installer (`install.sh`) mentions available skills after installation. Use `--no-skills` to suppress:

```bash
# Default install — shows skills notice
curl -fsSL https://raw.githubusercontent.com/gfargo/strut/main/install.sh | bash

# Suppress skills notice
curl -fsSL https://raw.githubusercontent.com/gfargo/strut/main/install.sh | bash -s -- --no-skills
```

### Using `strut skills`

The `skills` command installs context files in the format your editor expects:

```bash
strut skills list                          # See available steering and skills
strut skills install                       # Kiro (default)
strut skills install --format claude       # Claude Code
strut skills install --format cursor       # Cursor
strut skills install --format copilot      # GitHub Copilot
strut skills install --format all          # All formats at once
```

### Manual copy or symlink

```bash
# Copy (snapshot — won't update with strut upgrade)
cp -r ~/.strut/.kiro/skills/ <your-project>/.kiro/skills/strut/

# Symlink (auto-updates with strut upgrade)
mkdir -p <your-project>/.kiro/skills
ln -s ~/.strut/.kiro/skills <your-project>/.kiro/skills/strut
```

## Supported Formats

| Format | Steering destination | Skills destination |
|--------|---------------------|-------------------|
| `kiro` | `.kiro/steering/strut-*.md` | `.kiro/skills/strut/` |
| `claude` | `CLAUDE.md` | `.claude/commands/strut-*.md` (as `/slash` commands) |
| `cursor` | `.cursorrules` | `.cursorrules` (appended) |
| `windsurf` | `.windsurfrules` | `.windsurfrules` (appended) |
| `zed` | `.rules` | `.rules` (appended) |
| `copilot` | `.github/copilot-instructions.md` | Same file (appended) |
| `cline` | `.clinerules` | `.clinerules` (appended) |
| `agents` | `AGENTS.md` | `AGENTS.md` (appended) |
| `generic` | `docs/strut-context.md` | `docs/strut-skills.md` |

Tools that use a single rules file (Cursor, Windsurf, etc.) get both steering and skills concatenated into one file. Tools with separate mechanisms (Kiro, Claude Code) keep them separate.

## Writing Custom Skills

Add a new skill by creating a directory under `.kiro/skills/`:

```
.kiro/skills/my-custom-workflow/
└── SKILL.md
```

With frontmatter:

```markdown
---
name: my-custom-workflow
description: Description of when to use this skill.
---

# My Custom Workflow

Step-by-step commands here...
```

Run `strut skills install` to propagate it to your project.

## Want support for another tool?

We're always looking to support more agentic tooling. If your editor or AI assistant isn't listed above, we'd love to add it. The integration is usually straightforward — most tools just need a rules file or context directory in a specific location.

- **Open an issue** at [github.com/gfargo/strut/issues](https://github.com/gfargo/strut/issues) with the tool name and how it loads context files
- **Edit this wiki page** directly if you know the format and want to contribute
- **Submit a PR** adding a new format handler to `lib/cmd_skills.sh` — each format is a small function (~15 lines)

## Related

- [[CLI Reference]] — `strut skills` command reference
- [[Contributing]] — Development setup
- [[Code Conventions]] — What the steering docs enforce
