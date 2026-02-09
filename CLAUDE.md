# Project Context

## Methodology

This project follows **Spec-Driven Development (SDD)**: specs are written before code, and implementations are validated against those specs. Always read the relevant spec before implementing or modifying a feature.

## Documentation Map

```
docs/                     # Strategy, requirements, architecture
specs/api/openapi/        # OpenAPI specs (source of truth for API contracts)
specs/data/schemas/        # JSON Schema definitions (source of truth for data models)
specs/events/             # AsyncAPI event specs
adr/                      # Architecture Decision Records
.claude/skills/           # Implementation guidance (auto & user-invocable)
```

## File Structure

### Backend (`src/`)
```
src/
├── handlers/     # HTTP request handlers
├── services/     # Business logic
├── models/       # SQLAlchemy models
├── schemas/      # Pydantic schemas
├── repositories/ # Data access layer
├── middleware/    # HTTP middleware
└── utils/        # Shared utilities
```

### Frontend (`src/`)
```
src/
├── components/   # React components (ui/, feature/)
├── pages/        # Route-level components
├── hooks/        # Custom hooks
├── stores/       # Zustand stores
├── api/          # API client
├── utils/        # Utilities
└── types/        # TypeScript types
```

## Tech Stack

- **Backend**: Python 3.11, FastAPI, SQLAlchemy 2.0, Pydantic v2, Alembic
- **Frontend**: React 18 + TypeScript, Zustand, React Query, Tailwind CSS, Vite, React Router v6
- **Database**: PostgreSQL 15, Redis 7
- **Testing**: Pytest (backend), Jest + React Testing Library (frontend), OpenAPI validator (contracts)
- **Tooling**: Ruff + Black (Python), ESLint + Prettier (TS), mypy (Python)
- **Infra**: Docker + Docker Compose, GitHub Actions

**Version-critical**: Python 3.11+ (match statements, tomllib), Node 20.x LTS, PostgreSQL 15 (MERGE, JSON improvements), Pydantic v2 syntax (`model_config = ConfigDict(...)` not `class Config`)

## Naming Conventions

### Python
- Files: `snake_case.py` | Classes: `PascalCase` | Functions: `snake_case` | Constants: `UPPER_SNAKE_CASE` | Private: `_leading_underscore`

### TypeScript
- Files: `kebab-case.tsx` (components), `kebab-case.ts` (utilities) | Components: `PascalCase` | Functions: `camelCase` | Hooks: `useCamelCase` | Constants: `UPPER_SNAKE_CASE` | Types: `PascalCase`

### Database
- Tables: `snake_case` plural (`users`) | Columns: `snake_case` | Indexes: `idx_{table}_{column}` | Foreign keys: `fk_{table}_{ref_table}`

## Import Order

**Python**: stdlib -> third-party -> internal
**TypeScript**: external -> internal -> types (last)

## Git Conventions

- Branches: `feature/`, `fix/`, `hotfix/`, `chore/`
- Commits: `type(scope): description` (types: feat, fix, docs, style, refactor, test, chore)

## Error Handling

### Backend
- Use custom exception classes with code, message, status
- Match error codes to OpenAPI spec; log with correlation IDs
- API errors follow: `{"error": {"code": "ERROR_CODE", "message": "...", "details": {}}}`

### Frontend
- Error boundaries for components; handle loading/error/empty states
- User-friendly messages; log to monitoring service

## Gotchas

- **SQLAlchemy async**: Use `async_session` + `await` — never `session.query().get()`; use `await session.get(Model, id)`
- **Pydantic v2**: Use `model_config = ConfigDict(from_attributes=True)` not `class Config: orm_mode = True`
- **FastAPI DI**: Always inject dependencies via `Depends()`
- **React Query keys**: Include all parameters in query keys to avoid stale data
- **Zustand updates**: Always create new references for nested objects (spread/immer)
- **TypeScript strict**: Never use `any`; use `unknown` if type is truly unknown
- **UUIDs**: Use `uuid.uuid4()` and UUID column types, not string IDs
- **Timezones**: Always `datetime.now(timezone.utc)`, never `datetime.now()`
- **N+1 queries**: Use eager loading or `selectinload`
- **Env vars**: Never hardcode config values
- **Docker cache**: Order Dockerfile layers from least to most frequently changed

## Current Sprint

Update this section with current sprint info as needed.
