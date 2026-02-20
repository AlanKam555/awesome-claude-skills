# CLAUDE.md — Awesome Claude Skills

## Project Overview

**Awesome Claude Skills** is a curated marketplace of practical Claude Skills for Claude.ai, Claude Code, and the Claude API. Maintained by [ComposioHQ](https://github.com/ComposioHQ), it provides 100+ ready-made skills covering document processing, app automation (via Composio/Rube MCP), development tools, productivity, creative media, and more.

- **License**: Apache 2.0 (individual skills may carry their own licenses)
- **Marketplace registry**: `.claude-plugin/marketplace.json`
- **Plugin version**: 2.0.0

---

## Repository Structure

```
awesome-claude-skills/
├── .claude-plugin/
│   └── marketplace.json          # Plugin registry for all skills
├── README.md                     # Main documentation & skill index
├── CONTRIBUTING.md               # Contribution guidelines
│
├── template-skill/               # Minimal SKILL.md template
│   └── SKILL.md
├── skill-creator/                # Meta-skill: guides creating new skills
│   ├── SKILL.md
│   └── scripts/
│       ├── init_skill.py         # Scaffold a new skill directory
│       └── package_skill.py      # Validate & zip a skill for distribution
├── skill-share/                  # Create + post skills to Slack via Rube
│   └── SKILL.md
│
├── connect/                      # Connect Claude to 1000+ apps (Composio)
│   └── SKILL.md
├── connect-apps/                 # Connect apps integration helper
├── connect-apps-plugin/          # Claude Code plugin for connect-apps
│   ├── README.md
│   └── commands/
├── composio-sdk/                 # Composio SDK reference skill
│   ├── SKILL.md
│   ├── AGENTS.md
│   └── rules/                   # Granular reference docs (loaded on demand)
│
├── <skill-name>/                 # Each skill lives in its own folder
│   ├── SKILL.md                  # Required: frontmatter + instructions
│   ├── scripts/                  # Optional: Python/Bash helpers
│   ├── references/               # Optional: docs loaded into context
│   ├── assets/                   # Optional: templates, fonts, images
│   └── LICENSE.txt               # Optional: per-skill license
│
└── document-skills/              # Nested skill group (docx/pdf/pptx/xlsx)
    ├── docx/
    ├── pdf/
    ├── pptx/
    └── xlsx/
```

---

## Skill Anatomy

Every skill is a **folder** with a required `SKILL.md` file.

### `SKILL.md` Format

```markdown
---
name: skill-name           # Required: hyphen-case identifier
description: One sentence describing what the skill does and when to use it.
# Optional fields:
license: Complete terms in LICENSE.txt
requires:
  mcp: [rube]              # Declares MCP server dependencies
tags: [tag1, tag2]
---

# Skill Name

Detailed instructions written for Claude (not end users).
Use imperative/infinitive form: "To do X, call Y" not "You should do X".
```

### YAML Frontmatter Rules

| Field | Required | Notes |
|-------|----------|-------|
| `name` | Yes | Lowercase, hyphen-separated. Determines skill identity. |
| `description` | Yes | Drives auto-trigger matching. Be specific about when to use the skill. Write in third-person ("This skill should be used when…"). |
| `license` | No | Reference to a `LICENSE.txt` in the skill folder. |
| `requires.mcp` | No | List of MCP servers needed (e.g., `[rube]`). |
| `tags` | No | Array of keyword tags. |

### Optional Bundled Resources

| Directory | Purpose |
|-----------|---------|
| `scripts/` | Executable Python/Bash code. Run without loading into context when possible. |
| `references/` | Docs, schemas, API specs loaded into context by Claude as needed. Keep SKILL.md lean; detailed material goes here. |
| `assets/` | Output resources — templates, fonts, images, boilerplate — not loaded into context but used in output. |

### Progressive Disclosure Loading

1. **Frontmatter only** (`name` + `description`) — always in context (~100 words)
2. **Full SKILL.md body** — loaded when skill triggers (<5k words recommended)
3. **Bundled resources** — loaded by Claude on demand

---

## Skill Categories (from marketplace.json)

| Category key | Skills |
|---|---|
| `business-marketing` | brand-guidelines, competitive-ads-extractor, domain-name-brainstormer, internal-comms, lead-research-assistant |
| `communication-writing` | content-research-writer, meeting-insights-analyzer, twitter-algorithm-optimizer |
| `creative-media` | canvas-design, image-enhancer, slack-gif-creator, theme-factory, video-downloader |
| `development` | artifacts-builder, changelog-generator, developer-growth-analysis, mcp-builder, skill-creator, webapp-testing, template-skill |
| `productivity-organization` | file-organizer, invoice-organizer, raffle-winner-picker, tailored-resume-generator, document-skills-* |
| `crm` | close, hubspot, pipedrive, salesforce, zoho-crm |
| `project-management` | asana, basecamp, clickup, jira, linear, monday, notion, todoist, trello, wrike |
| `communication` | discord, microsoft-teams, slack, telegram, whatsapp |
| `email` | activecampaign, brevo, convertkit, gmail, klaviyo, mailchimp, outlook, postmark, sendgrid |
| `devops` | bitbucket, circleci, datadog, github, gitlab, pagerduty, posthog, render, sentry, vercel |
| `storage-docs` | airtable, box, confluence, dropbox, google-drive, notion, one-drive |
| `spreadsheets` | coda, googlesheets |
| `calendar` | cal-com, calendly, google-calendar, outlook-calendar |
| `social-media` | instagram, linkedin, reddit, tiktok, twitter, youtube |
| `ecommerce` | shopify, square, stripe |
| `analytics` | amplitude, google-analytics, mixpanel, posthog, segment |
| `support` | freshdesk, freshservice, helpdesk, intercom, zendesk |
| `hr` | bamboohr |
| `design` | canva, figma, miro |
| `automation` | make, zoom |

---

## Composio / Rube MCP Automation Skills

Skills suffixed with `-automation` interact with SaaS apps through **Rube MCP** (backed by Composio).

### How They Work

1. **Setup**: Add `https://rube.app/mcp` as an MCP server. No API key needed.
2. **Authenticate**: Call `RUBE_MANAGE_CONNECTIONS` with the toolkit name to initiate OAuth.
3. **Discover tools**: Always call `RUBE_SEARCH_TOOLS` first to get current tool schemas.
4. **Execute workflows**: Follow the ordered tool sequences documented in the skill.

### Automation Skill Structure

Each automation `SKILL.md` follows this convention:

```
## Prerequisites
- MCP server requirement
- Active connection setup steps

## Core Workflows
### N. Workflow Name
**When to use**: ...
**Tool sequence**: (ordered list)
**Key parameters**: ...
**Pitfalls**: ...

## Common Patterns
- ID resolution patterns
- Pagination patterns
- Safety guards

## Known Pitfalls
- Consolidated list

## Quick Reference
| Task | Tool Slug | Key Params |
```

### General Automation Conventions

- Always call `RUBE_SEARCH_TOOLS` before executing any tool to get live schemas.
- Always verify connection status is `ACTIVE` before running workflows.
- List endpoints paginate via `page`/`per_page` (max 100); iterate until empty.
- Require explicit user confirmation before destructive operations (deletes, merges, sends).
- Never assume tool slugs — discover them via `RUBE_SEARCH_TOOLS`.

---

## Connect Plugin (connect-apps-plugin)

Enables Claude Code to take real actions across 500+ apps:

```bash
# Install
claude --plugin-dir ./connect-apps-plugin

# Setup (run once)
/connect-apps:setup
# Paste your API key from platform.composio.dev

# Restart
exit && claude
```

The plugin handles OAuth and persists connections between sessions.

---

## Development Workflows

### Creating a New Skill

```bash
# 1. Scaffold the skill directory
python skill-creator/scripts/init_skill.py <skill-name> --path ./<skill-name>

# 2. Edit SKILL.md and add resources
# 3. Validate and package for distribution
python skill-creator/scripts/package_skill.py ./<skill-name>
# Creates: <skill-name>.zip (only if validation passes)
```

Validation checks:
- YAML frontmatter format and required fields
- Naming conventions (lowercase, hyphen-separated)
- Description completeness
- File organization and resource references

### Registering a Skill in the Marketplace

Add an entry to `.claude-plugin/marketplace.json` under `plugins`:

```json
{
  "name": "skill-name",
  "description": "One-sentence description matching SKILL.md description.",
  "source": "./skill-name",
  "category": "category-key"
}
```

### Installing a Skill (Claude Code)

```bash
mkdir -p ~/.config/claude-code/skills/
cp -r skill-name ~/.config/claude-code/skills/
```

The skill loads automatically on `claude` start and activates when relevant.

### Installing a Skill (Claude.ai)

Click the skill icon (🧩) in the chat interface → Add skill from marketplace or upload zip.

### Using Skills via API

```python
import anthropic

client = anthropic.Anthropic(api_key="your-api-key")
response = client.messages.create(
    model="claude-3-5-sonnet-20241022",
    skills=["skill-id-here"],
    messages=[{"role": "user", "content": "Your prompt"}]
)
```

---

## Contributing

### Skill Requirements Checklist

- [ ] Solves a **real problem** (not hypothetical)
- [ ] Has a distinct `name` and specific `description` in YAML frontmatter
- [ ] Uses **imperative/infinitive** writing style in body
- [ ] Includes practical examples
- [ ] Tested across relevant platforms (Claude.ai / Claude Code / API)
- [ ] Confirms before destructive operations
- [ ] Added to `README.md` in alphabetical order within the correct category
- [ ] Added to `.claude-plugin/marketplace.json` with matching `description`

### PR Convention

- **Branch**: `add-<skill-name>`
- **Title**: `Add [Skill Name] skill`
- **Description**: Include use case, target audience, attribution (if applicable)

### README Skill Entry Format

```markdown
- [Skill Name](./skill-name/) - One-sentence description. *By [@author](link)*
```

No emojis; consistent punctuation; alphabetical within category.

### Attribution Format

```markdown
**Inspired by:** [Person Name]'s workflow
```

---

## Writing Instructions for Claude

Skills are **instructions for Claude, not end users**. Key principles:

- Write in **imperative/infinitive** form: "To accomplish X, call Y" (not "You should…")
- Include only **non-obvious, procedural** information — Claude already has general knowledge
- Document **tool sequences** in order with prerequisites clearly marked
- List **known pitfalls** (API limits, silent failures, error codes)
- Reference bundled resources explicitly so Claude knows to use them
- Keep SKILL.md under 5k words; move reference material to `references/` files
- For `references/` files over 10k words, include grep search patterns in SKILL.md

---

## Key Files Quick Reference

| File | Purpose |
|------|---------|
| `README.md` | Human-facing index of all skills and usage docs |
| `CONTRIBUTING.md` | Detailed contribution guide and SKILL.md template |
| `.claude-plugin/marketplace.json` | Machine-readable plugin registry (v2.0.0) |
| `template-skill/SKILL.md` | Minimal blank template for new skills |
| `skill-creator/SKILL.md` | Meta-skill for creating & packaging skills |
| `skill-creator/scripts/init_skill.py` | CLI: scaffold new skill directory |
| `skill-creator/scripts/package_skill.py` | CLI: validate + zip skill for distribution |
| `connect/SKILL.md` | Composio-based app action skill |
| `connect-apps-plugin/README.md` | Claude Code plugin install instructions |
| `composio-sdk/SKILL.md` | Composio SDK integration guide |
| `composio-sdk/rules/` | Granular reference docs for Composio patterns |

---

## External Resources

- [Claude Skills Overview](https://www.anthropic.com/news/skills)
- [Skills User Guide](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [Creating Custom Skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Skills API Documentation](https://docs.claude.com/en/api/skills-guide)
- [Composio Platform](https://platform.composio.dev)
- [Rube MCP](https://rube.app/mcp)
- [Composio Toolkits](https://composio.dev/toolkits)
