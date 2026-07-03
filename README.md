# Project Deep Dive

A Claude Code skill that systematically analyzes codebases and generates interactive HTML diagrams — architecture overviews, ER diagrams, state machines, sequence diagrams, and searchable API inventories.

## What It Does

When invoked on a project, this skill produces a set of interconnected HTML pages under `docs/project-deep-dive/`:

| File | Content |
|------|---------|
| `index.html` | Navigation hub linking all pages |
| `01-architecture-overview.html` | Module structure, layered dependencies, entry point statistics |
| `02-entity-relationship.html` | Core entity ER diagrams with full field listings |
| `03-state-machines.html` | State transition diagrams with field co-mutation details |
| `04-core-flows.html` | End-to-end sequence diagrams for key business scenarios |
| `05-api-inventory.html` | Searchable service interface directory |

All diagrams are rendered client-side using [Mermaid.js](https://mermaid.js.org/) (bundled inline — no CDN dependency). Each diagram supports zoom, pan, fit-to-screen, and fullscreen.

## Usage

Invoke from Claude Code:

```
/project-deep-dive
```

Or describe your intent naturally — Claude will activate the skill when the request matches (e.g., "help me understand this codebase", "map out the architecture").

## How It Works

The skill executes five phases sequentially:

1. **Business Understanding** — Reads docs, build files, entities, and API entry points to identify what the project does and its core scenarios. May ask one clarifying question.
2. **Architecture Scan** — Analyzes module dependencies, layering, and categorizes all entry points (HTTP, RPC, MQ, cron). Produces `01-architecture-overview.html`.
3. **Entity & State Machine Analysis** — Maps core business tables into ER diagrams (`02-entity-relationship.html`) and traces state enum transitions with field co-mutations (`03-state-machines.html`).
4. **Core Flow Tracing** — Follows the top 2–3 business scenarios from entry point to database, capturing sync/async boundaries. Produces `04-core-flows.html`.
5. **API Inventory & Index** — Catalogs all service interfaces grouped by domain, with a search box. Produces `05-api-inventory.html` and `index.html`.

## Project Structure

```
.
├── SKILL.md                        # Skill definition (instructions for Claude)
└── references/
    ├── html-template.html          # HTML page template with nav, zoom controls, styling
    ├── mermaid.min.js              # Bundled Mermaid.js (inlined into each page)
    └── mermaid-patterns.md         # Mermaid syntax reference for Chinese-labeled diagrams
```

## Requirements

- **Claude Code** with skill support
- The target project should be a git repository accessible in the working directory
- **CodeGraph** (optional) — if a `.codegraph/` index exists, the skill uses it for faster and more accurate code navigation; otherwise falls back to grep/find + file reads

## Output Characteristics

- **Self-contained HTML** — each page works offline with no external dependencies
- **Chinese annotations** — diagram labels, state names, and descriptions use Chinese for readability; code symbols stay in English
- **Interactive** — diagrams support zoom in/out, fit-to-screen, 1:1, fullscreen, and drag-to-pan
- **Incremental delivery** — files are written as each phase completes, not batched at the end
