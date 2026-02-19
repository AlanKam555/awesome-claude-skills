# CLAUDE.md — Awesome Claude Skills

This file documents the codebase structure, conventions, and development workflows for AI assistants working on this repository.

## Repository Overview

**awesome-claude-skills** is a curated collection of Claude Skills — modular, self-contained packages that extend Claude's capabilities with specialized knowledge, workflows, and tool integrations. Skills work across Claude.ai, Claude Code, and the Claude API.

The repository is maintained by ComposioHQ and is structured as a flat list of skill directories at the root, with one `SKILL.md` per skill.

---

## Repository Structure

```
awesome-claude-skills/
├── CLAUDE.md                    # This file
├── README.md                    # Public-facing catalog of all skills
├── CONTRIBUTING.md              # Contribution guidelines
├── .claude-plugin/
│   └── marketplace.json         # Plugin marketplace registry (Claude Code)
│
├── template-skill/              # Minimal starter template
│   └── SKILL.md
│
├── skill-creator/               # Meta-skill for building new skills
│   ├── SKILL.md
│   └── scripts/                 # init_skill.py, package_skill.py
│
├── connect-apps-plugin/         # Plugin to connect Claude to 500+ apps
│   ├── SKILL.md
│   └── commands/
│
├── composio-sdk/                # Skill for building agents with Composio SDK
│   ├── SKILL.md
│   └── rules/                   # Reference docs loaded on demand
│
├── slack-gif-creator/           # Example skill with bundled Python assets
│   ├── SKILL.md
│   ├── core/                    # Python modules
│   ├── templates/               # Animation templates
│   └── requirements.txt
│
├── canvas-design/               # Skill with bundled font assets
│   ├── SKILL.md
│   └── canvas-fonts/            # .ttf font files
│
├── <app>-automation/            # ~78 SaaS automation skills (Composio/Rube MCP)
│   └── SKILL.md
│
└── <other-skills>/              # Standalone skills (text-only or with resources)
    └── SKILL.md
```

---

## Skill Anatomy

Every skill is a directory containing a required `SKILL.md` and optional bundled resources.

### SKILL.md Structure

```markdown
---
name: skill-name          # kebab-case, required
description: One sentence describing what this skill does and when Claude should use it.
license: ...              # optional
tags: [tag1, tag2]        # optional
requires:
  mcp: [rube]             # optional — declare MCP dependencies
---

# Skill Name

Brief description.

## When to Use This Skill
...

## Instructions / Workflows
...
```

**Critical rule:** The `name` and `description` YAML fields determine when Claude activates the skill. They must be precise and specific. Write `description` in third-person (e.g., "This skill should be used when…") rather than imperative.

### Optional Bundled Resource Directories

| Directory | Purpose |
|---|---|
| `scripts/` | Executable Python/Bash scripts for deterministic, repeatable tasks |
| `references/` | Markdown docs loaded into context as needed (API docs, schemas, policies) |
| `assets/` | Files used in output but not read into context (fonts, templates, images) |
| `rules/` | Used by some skills (e.g., composio-sdk) as structured reference files |

### Progressive Loading Model

1. **Metadata** (name + description) — always in context (~100 words)
2. **SKILL.md body** — loaded when skill triggers (<5k words recommended)
3. **Bundled resources** — loaded by Claude only as needed (unlimited)

---

## Skill Categories

### Standalone Skills (self-contained)

Skills that work with Claude's built-in capabilities — no external MCP server needed.

Examples: `slack-gif-creator`, `canvas-design`, `changelog-generator`, `skill-creator`, `mcp-builder`, `webapp-testing`, `brand-guidelines`, `tailored-resume-generator`

### Composio/Rube MCP Automation Skills (~78 skills)

Skills that automate SaaS apps via [Rube MCP](https://rube.app/mcp). Each has `requires: mcp: [rube]` in frontmatter and follows this pattern:

- Prerequisites: Rube MCP connected, app authenticated via `RUBE_MANAGE_CONNECTIONS`
- Pattern: always call `RUBE_SEARCH_TOOLS` first to get current tool schemas
- Document tool sequences per workflow with required vs. optional steps, key parameters, and known pitfalls

Automation skill categories: CRM & Sales, Project Management, Communication, Email, Code & DevOps, Storage, Spreadsheets, Calendar, Social Media, Marketing, Support, E-commerce, Design, Analytics, HR, Automation Platforms.

### Composio SDK Skill

`composio-sdk/` — a comprehensive skill for building AI agents and apps with the Composio TypeScript SDK. Uses a `rules/` directory for modular reference docs loaded on demand.

---

## Key Conventions

### Writing Style in SKILL.md

- Use **imperative/infinitive form** (verb-first): "To accomplish X, do Y" — not "You should do X" or "Use this to do X"
- Write for another Claude instance, not for end users
- Focus on procedural knowledge and non-obvious details
- Keep SKILL.md lean; move detailed references to `references/` files
- If reference files exceed 10k words, include grep search patterns in SKILL.md

### YAML Frontmatter

- `name`: kebab-case, matches directory name
- `description`: must accurately reflect activation conditions; quote strings containing colons (prevents YAML parse errors)
- `tags`: optional array for categorization
- `requires.mcp`: declare MCP server dependencies (e.g., `[rube]`)
- `license`: reference external license file if applicable

### Naming Conventions

- Skill directories: `lowercase-with-hyphens`
- Automation skills: `<app-name>-automation` (e.g., `github-automation`, `slack-automation`)
- Scripts: snake_case Python files

### README.md Catalog

- All skills in this repo appear in README.md under a category heading
- Format: `- [Skill Name](./skill-dir/) - One-sentence description.`
- No emojis, consistent punctuation, alphabetical order within categories
- External skills (not in this repo) link to external GitHub URLs

### marketplace.json

Located at `.claude-plugin/marketplace.json`. Registers skills for Claude Code's plugin marketplace. Each entry has:
```json
{
  "name": "skill-name",
  "description": "...",
  "source": "./skill-dir",
  "category": "category-slug"
}
```
When adding a new in-repo skill, add an entry here alongside README.md.

---

## Development Workflows

### Adding a New Skill

1. Create `skill-name/SKILL.md` with proper YAML frontmatter
2. Add any scripts/references/assets subdirectories as needed
3. Add entry to README.md in the appropriate category (alphabetical order)
4. Add entry to `.claude-plugin/marketplace.json`
5. Submit PR titled: `"Add [Skill Name] skill"`

### Using the Skill Creator

The `skill-creator` skill provides a guided process for building new skills:

```bash
# Initialize a new skill from template
skill-creator/scripts/init_skill.py <skill-name> --path <output-directory>

# Validate and package a skill for distribution
skill-creator/scripts/package_skill.py <path/to/skill-folder>
```

Packaging validates YAML frontmatter, naming conventions, directory structure, and description quality before creating a distributable `.zip`.

### Adding an Automation Skill (Rube MCP pattern)

For new SaaS automation skills follow this SKILL.md structure:

```markdown
---
name: <app>-automation
description: Automate <App>: <capabilities>. Use via Rube MCP (Composio).
requires:
  mcp: [rube]
---

# <App> Automation via Rube MCP

## Prerequisites
- Rube MCP connected (RUBE_SEARCH_TOOLS available)
- Active <App> connection via RUBE_MANAGE_CONNECTIONS with toolkit `<app>`

## Setup
1. Verify RUBE_SEARCH_TOOLS responds
2. Call RUBE_MANAGE_CONNECTIONS with toolkit `<app>`
3. Follow auth link if connection is not ACTIVE

## Core Workflows

### 1. <Workflow Name>
**When to use**: ...
**Tool sequence**:
1. `TOOL_SLUG` - description [Required/Optional/Prerequisite]
**Key parameters**: ...
**Pitfalls**: ...
```

---

## Git Workflow

- Default branch: `main`
- PR branch naming: `add-<skill-name>` (contributor convention)
- Commit message convention: `"Add [Skill Name] skill"`
- No CI/CD pipeline — this is a content/documentation repository with no build step or test suite

---

## No Build System

This repository has **no package.json, Makefile, or test suite**. There is nothing to install or run at the repo level. Individual skills may have their own dependencies:

- Python skills (e.g., `slack-gif-creator`): `pip install -r requirements.txt` inside the skill directory
- The `webapp-testing` skill uses Playwright; install separately per its SKILL.md

---

## External Integrations

- **Composio / Rube MCP**: Used by all `*-automation` skills. Rube MCP endpoint: `https://rube.app/mcp`. No API key needed to add as an MCP server; authentication per-app is handled via OAuth through `RUBE_MANAGE_CONNECTIONS`.
- **Composio SDK**: Used by `composio-sdk` skill for programmatic agent/app building. Requires `@composio/core` npm package and a Composio API key.
- **Claude Skills API**: Skills can be loaded via `client.messages.create(model=..., skills=[...])` in the Anthropic Python/JS SDK.

---

## Important Files

| File | Purpose |
|---|---|
| `README.md` | Public-facing catalog — update when adding skills |
| `CONTRIBUTING.md` | Contributor guide with PR process and skill quality standards |
| `.claude-plugin/marketplace.json` | Claude Code marketplace registry — update when adding in-repo skills |
| `template-skill/SKILL.md` | Minimal SKILL.md template for new skills |
| `skill-creator/SKILL.md` | Full guide for creating skills (the meta-skill) |
| `composio-sdk/SKILL.md` | Guide for building agents/apps with Composio TypeScript SDK |
