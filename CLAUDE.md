# CLAUDE.md

## Project Overview

This is Anthropic's official **Agent Skills** repository — a collection of skills (modular packages) that extend Claude's capabilities with specialized knowledge, workflows, and tool integrations. Skills are folders of instructions, scripts, and resources that Claude loads dynamically to improve performance on specialized tasks.

The repository serves as both a reference implementation and a marketplace of skills available to Claude users via Claude Code plugins, Claude.ai, and the Claude API.

Specification: https://agentskills.io/specification

## Repository Structure

```
claude-skills/
├── CLAUDE.md                          # This file
├── README.md                          # Project overview and installation instructions
├── THIRD_PARTY_NOTICES.md             # License attributions (BSD-2, GPLv3)
├── .gitignore                         # VCS exclusions
├── .claude-plugin/
│   ├── agent-skills-spec.md           # Links to agentskills.io spec
│   └── marketplace.json               # Plugin registry (2 plugin bundles)
├── spec/
│   └── agent-skills-spec.md           # Points to https://agentskills.io/specification
├── template/
│   └── SKILL.md                       # Minimal skill template
└── skills/                            # All skills (17 total)
    ├── algorithmic-art/               # Generative art using p5.js
    ├── brand-guidelines/              # Anthropic brand colors/fonts/styling
    ├── canvas-design/                 # Visual design with Cairo/Matplotlib
    ├── doc-coauthoring/               # 3-stage documentation co-authoring workflow
    ├── docx/                          # Word document processing (source-available)
    ├── frontend-design/               # Web UI design principles
    ├── internal-comms/                # Company communication templates
    ├── mcp-builder/                   # Model Context Protocol server guide
    ├── pdf/                           # PDF processing/forms (source-available)
    ├── pptx/                          # PowerPoint creation (source-available)
    ├── skill-creator/                 # Meta-skill for creating new skills
    ├── slack-gif-creator/             # Animated GIF creation for Slack
    ├── theme-factory/                 # Presentation theme styling
    ├── web-artifacts-builder/         # React/Tailwind artifact builder
    ├── webapp-testing/                # Playwright automation
    └── xlsx/                          # Excel/spreadsheet operations (source-available)
```

## Skill Anatomy

Every skill follows this structure:

```
skill-name/
├── SKILL.md          # Required — YAML frontmatter (name, description) + markdown instructions
├── scripts/          # Optional — Executable Python/Bash scripts
├── references/       # Optional — Documentation loaded into context as needed
└── assets/           # Optional — Files used in output (templates, icons, fonts)
```

### SKILL.md Format

```yaml
---
name: lowercase-hyphenated-name    # Required, max 64 chars
description: What it does and when to use it  # Required, max 1024 chars
license: Complete terms in LICENSE.txt  # Optional
---

# Skill Name
[Markdown instructions below]
```

- `name` and `description` are the only required frontmatter fields
- The description is the primary triggering mechanism — it determines when Claude activates the skill
- The markdown body is only loaded after the skill triggers

### Progressive Disclosure (Three-Level Loading)

1. **Metadata** (name + description) — always in context (~100 words)
2. **SKILL.md body** — loaded when skill triggers (<5k words, keep under 500 lines)
3. **Bundled resources** — loaded as needed (scripts can execute without reading into context)

## Plugin Bundles

Defined in `.claude-plugin/marketplace.json`:

- **document-skills**: xlsx, docx, pptx, pdf (source-available, production-grade)
- **example-skills**: algorithmic-art, brand-guidelines, canvas-design, doc-coauthoring, frontend-design, internal-comms, mcp-builder, skill-creator, slack-gif-creator, theme-factory, web-artifacts-builder, webapp-testing (Apache 2.0)

## Key Technical Patterns

### Office Document Processing (docx, pptx, xlsx)

These skills share a common `office/` utility layer:

- `office/soffice.py` — LibreOffice CLI wrapper
- `office/unpack.py` — ZIP extraction (DOCX/PPTX/XLSX are ZIP archives)
- `office/pack.py` — ZIP repackaging
- `office/validate.py` — XSD schema validation against ISO/ECMA standards
- `office/helpers/` — XML manipulation (merge_runs, simplify_redlines)
- `office/validators/` — Document-specific validators (base, docx, pptx, redlining)
- `office/schemas/` — XSD definitions

### PDF Processing (pdf)

- Uses pypdf for field extraction and form filling
- Scripts handle: form field extraction, form filling with annotations, PDF-to-image conversion, bounding box validation

### Skill Creator (skill-creator)

Meta-skill with helper scripts:
- `scripts/init_skill.py` — Template-based skill generator
- `scripts/package_skill.py` — Skill packaging and validation
- `scripts/quick_validate.py` — SKILL.md frontmatter validation

## Licensing

- **Apache 2.0**: Most example skills (algorithmic-art, canvas-design, frontend-design, brand-guidelines, internal-comms, mcp-builder, skill-creator, theme-factory, web-artifacts-builder, webapp-testing, slack-gif-creator)
- **Source-Available (proprietary)**: docx, pdf, pptx, xlsx — shared as reference implementations
- **Third-party**: BSD-2-Clause (imageio), GPLv3 (FFmpeg 7.0.2)

## Development Conventions

### This is a Content Repository

There is no build system, no package.json, no test runner, no CI/CD pipeline. Skills are content + code bundles, not compiled software. Changes are made directly to SKILL.md files, Python scripts, and reference documents.

### Writing Skills

- Use imperative/infinitive form in instructions
- Keep SKILL.md under 500 lines; split longer content into `references/` files
- Only include information Claude doesn't already know — challenge each paragraph's token cost
- Include "when to use" information in the frontmatter description, not the body
- Avoid extraneous files (README.md, CHANGELOG.md, INSTALLATION_GUIDE.md) inside skills
- Test added scripts by running them to verify correctness
- References should be one level deep from SKILL.md (no deeply nested references)
- For reference files >100 lines, include a table of contents at the top

### Editing Existing Skills

- Read the full SKILL.md and any referenced scripts before making changes
- Understand the progressive disclosure structure before modifying
- Shared office utilities (under `scripts/office/`) are used by docx, pptx, and xlsx — changes affect all three
- Source-available skills (docx, pdf, pptx, xlsx) have LICENSE.txt files — do not change license terms

### Git Workflow

- Main branch: `main`
- Remote: `origin`
- No CI checks or pre-commit hooks configured
