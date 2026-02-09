# Project Name

**Status**: Planning
**Version**: 1.0.0

## Overview

[Brief description of the project]

## Documentation Structure

This project follows **Spec-Driven Development (SDD)** principles. Documentation is organized as follows:

```
project-root/
│
├── docs/                          # Project documentation
│   ├── 00-PROJECT-OVERVIEW.md     # High-level project summary
│   ├── 01-PRD.md                  # Product Requirements Document
│   ├── 02-ARCHITECTURE.md         # System architecture & design
│   ├── 03-API-SPECIFICATION.md    # API contracts overview
│   ├── 04-DATA-MODELS.md          # Database schemas & data structures
│   ├── 05-WORKFLOWS.md            # User flows & processes
│   ├── 06-SECURITY.md             # Security requirements
│   ├── 07-DEPLOYMENT.md           # Deployment & infrastructure
│   └── 08-DEVELOPMENT-GUIDE.md    # Developer setup & workflows
│
├── specs/                         # Machine-readable specifications
│   ├── api/openapi/               # OpenAPI specs
│   ├── data/schemas/              # JSON Schema definitions
│   ├── events/                    # AsyncAPI event specs
│   └── integration/               # Third-party integration docs
│
├── .claude/                       # Claude Code skills & context
│   ├── skills/                    # Auto & user-invocable skills
│   └── CLAUDE.md                  # (optional) additional context
│
├── CLAUDE.md                      # Always-loaded project context
│
├── adr/                           # Architecture Decision Records
│
└── README.md                      # This file
```

### Documentation Hierarchy

| Level | Location | Purpose |
|-------|----------|---------|
| High Level | `docs/` | Strategy, requirements, architecture |
| Mid Level | `specs/` | Technical contracts & schemas |
| Detail Level | `.claude/skills/` | Implementation guidance |
| Context | `CLAUDE.md` | Always-loaded project conventions & gotchas |
| Decisions | `adr/` | Why we chose specific approaches |

## Quick Start

See [Development Guide](./docs/08-DEVELOPMENT-GUIDE.md) for setup instructions.

## Key Documents

- [Project Overview](./docs/00-PROJECT-OVERVIEW.md) - What this project is about
- [PRD](./docs/01-PRD.md) - What we're building and why
- [Architecture](./docs/02-ARCHITECTURE.md) - How the system is designed
- [API Spec](./docs/03-API-SPECIFICATION.md) - API contract overview
- [Project Context](./CLAUDE.md) - Tech stack, conventions, and gotchas

## Contributing

1. Read the [Development Guide](./docs/08-DEVELOPMENT-GUIDE.md)
2. Follow conventions in [CLAUDE.md](./CLAUDE.md)
3. Update specs before implementing changes
4. Write tests that validate against specs

## AI-Assisted Development

This project is structured for AI-assisted development using [Claude Code](https://claude.com/claude-code):
- **CLAUDE.md**: Always-loaded project context (tech stack, conventions, gotchas)
- **Skills**: Auto-invoked domain skills (backend, frontend, api-design, database, testing)
- **Workflows**: User-invocable via `/implement-feature`, `/fix-bug`, `/refactor`
