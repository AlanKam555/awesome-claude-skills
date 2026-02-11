# CLAUDE.md

This file provides guidance for AI assistants working with the **Awesome Claude Skills** repository.

## Repository Overview

A curated marketplace of practical Claude Skills maintained by ComposioHQ. Skills are modular, self-contained packages that extend Claude's capabilities across Claude.ai, Claude Code, and the Claude API. The repository contains 100+ skills organized by category.

**License:** Apache 2.0 (individual skills may have their own licenses)

## Repository Structure

```
awesome-claude-skills/
├── README.md                        # Main documentation and skills listing
├── CONTRIBUTING.md                  # Contribution guidelines and standards
├── .claude-plugin/
│   └── marketplace.json             # Centralized plugin registry (100+ entries)
├── connect-apps-plugin/             # Plugin for connecting Claude to 500+ apps
│   ├── README.md
│   └── commands/
├── template-skill/                  # Minimal template for new skills
│   └── SKILL.md
├── skill-creator/                   # Guide for creating skills
│   ├── SKILL.md
│   ├── LICENSE.txt
│   └── scripts/
├── <skill-name>/                    # Each skill is a self-contained folder
│   ├── SKILL.md                     # Required: instructions + YAML frontmatter
│   ├── scripts/                     # Optional: executable code
│   ├── references/                  # Optional: documentation loaded into context
│   └── assets/                      # Optional: templates, images, boilerplate
└── ...                              # 100+ skill directories
```

### Skill Categories

Skills are organized into these categories (matching `marketplace.json` category values):

- **Document Processing** - Word, PDF, PowerPoint, spreadsheet manipulation
- **Development & Code Tools** (`development`) - Code generation, testing, DevOps
- **Data & Analysis** - CSV analysis, database queries, research
- **Business & Marketing** (`business-marketing`) - Branding, lead gen, competitive analysis
- **Communication & Writing** (`communication-writing`) - Content creation, meeting analysis
- **Creative & Media** (`creative-media`) - Image, video, design tools
- **Productivity & Organization** (`productivity`) - File organization, resume generation
- **Collaboration & Project Management** - Git workflows, Google Workspace
- **Security & Systems** - Forensics, threat hunting
- **App Automation via Composio** - 78 pre-built SaaS automation skills

## Key Files

| File | Purpose |
|------|---------|
| `README.md` | Full skills listing, quickstart guide, usage instructions |
| `CONTRIBUTING.md` | Contribution standards, SKILL.md template, PR process |
| `.claude-plugin/marketplace.json` | Plugin registry with name, description, source, category |
| `template-skill/SKILL.md` | Minimal starting template for new skills |
| `skill-creator/SKILL.md` | Comprehensive guide for creating skills |

## SKILL.md Format

Every skill requires a `SKILL.md` file with YAML frontmatter:

```markdown
---
name: skill-name
description: One-sentence description of what this skill does and when to use it.
---

# Skill Name

[Detailed instructions, examples, and guidelines]
```

**Required YAML fields:**
- `name` - Unique identifier (lowercase, hyphenated)
- `description` - Clear one-sentence description of purpose and trigger conditions

**Optional YAML fields:**
- `license` - License reference (e.g., `Complete terms in LICENSE.txt`)
- `tags` - Categorization tags

## Conventions and Standards

### Naming

- Skill folder names: **lowercase with hyphens** (e.g., `changelog-generator`, `twitter-automation`)
- Names must be consistent across the skill folder, SKILL.md `name` field, README listing, and `marketplace.json`

### Writing Style

- SKILL.md instructions use **imperative/infinitive form** (verb-first), not second person
- Use objective, instructional language: "To accomplish X, do Y" not "You should do X"
- Descriptions use third person: "This skill should be used when..." not "Use this skill when..."
- No emojis in documentation files
- Consistent punctuation and formatting

### Skill Structure Tiers

- **Minimal:** Just `SKILL.md`
- **With scripts:** `SKILL.md` + `scripts/` (Python/Bash for deterministic tasks)
- **With references:** `SKILL.md` + `references/` (docs loaded into context as needed)
- **With assets:** `SKILL.md` + `assets/` (templates, images, boilerplate for output)
- **Complex:** Any combination of the above

### Progressive Disclosure

Skills use a three-level context loading system:

1. **Metadata** (name + description) - Always in context (~100 words)
2. **SKILL.md body** - Loaded when the skill triggers (<5k words)
3. **Bundled resources** - Loaded as needed by Claude (unlimited)

### Quality Requirements

All skills must:

1. Solve a real problem based on actual usage
2. Be well-documented with clear instructions and examples
3. Be accessible to non-technical users when possible
4. Include practical, real-world examples
5. Be tested across Claude.ai, Claude Code, and/or API
6. Confirm before destructive operations
7. Be portable across Claude platforms

## marketplace.json Schema

Each plugin entry in `.claude-plugin/marketplace.json` follows this structure:

```json
{
  "name": "skill-name",
  "description": "One-line description matching SKILL.md.",
  "source": "./skill-name",
  "category": "category-slug"
}
```

Category slugs: `business-marketing`, `communication-writing`, `creative-media`, `development`, `productivity`, `automation`, etc.

## Contributing Workflow

### Adding a New Skill

1. Create a folder using lowercase-hyphenated naming
2. Add a `SKILL.md` with proper YAML frontmatter
3. Optionally add `scripts/`, `references/`, `assets/` directories
4. Add the skill to `README.md` in the correct category (alphabetical order)
5. Add an entry to `.claude-plugin/marketplace.json`
6. Follow the format: `- [Skill Name](./skill-name/) - One-sentence description.`

### PR Guidelines

- **Title format:** "Add [Skill Name] skill"
- **Branch naming:** `add-skill-name`
- **Description must include:** what problem it solves, who uses the workflow, attribution/inspiration, usage example
- No emojis, consistent punctuation, alphabetical ordering within categories

### Attribution

When a skill is based on someone's workflow:

```markdown
**Inspired by:** [Person Name]'s workflow
```

Or for company-based:

```markdown
**Credit:** Based on [Company/Team]'s process
```

## Common Tasks

### Reviewing a Skill PR

1. Verify `SKILL.md` has valid YAML frontmatter with `name` and `description`
2. Check that the folder name matches the `name` field
3. Confirm the skill is added to `README.md` in the correct category, alphabetically
4. Confirm an entry exists in `marketplace.json` with matching name, description, and source path
5. Verify examples are practical and the skill solves a real use case
6. Check for no emojis in documentation and consistent formatting

### Creating a New Skill from Scratch

Use the skill-creator's init script:

```bash
skill-creator/scripts/init_skill.py <skill-name> --path <output-directory>
```

This generates the directory structure with SKILL.md template and example resource directories.

### Packaging a Skill

```bash
skill-creator/scripts/package_skill.py <path/to/skill-folder>
```

Validates the skill structure and creates a distributable zip file.

## Build and Test

There are no global build, test, or lint scripts at the repository level. Individual skills may contain their own scripts in `scripts/` directories (e.g., `artifacts-builder/scripts/init-artifact.sh`).

Validation is done per-skill via the `skill-creator/scripts/package_skill.py` script, which checks YAML frontmatter, naming conventions, directory structure, and description quality.
