---
name: database
description: "Schema-first database design for files in src/models, src/repositories, specs/data/schemas/, and migration files"
user-invocable: false
disable-model-invocation: false
---

# Database Development

## Schema-First Workflow

1. **Define** the data model in JSON Schema (`specs/data/schemas/`)
2. **Create** the migration file (`alembic revision --autogenerate -m "description"`)
3. **Create** the SQLAlchemy model
4. **Create** the repository
5. **Test** the data layer
6. **Run** migration (`alembic upgrade head`)

## Adding a New Table

1. Define JSON Schema (`specs/data/schemas/new-model.schema.json`)
2. Create migration: `alembic revision --autogenerate -m "create_new_table"`
3. Create SQLAlchemy model
4. Create repository
5. Run migration: `alembic upgrade head`

## Modifying an Existing Table

1. Update JSON Schema
2. Create migration
3. Update SQLAlchemy model
4. Update repository if needed
5. Run migration

## Performance Guidelines

- Always index columns used in WHERE clauses
- Use appropriate column types (UUID, not VARCHAR for IDs)
- Avoid N+1 queries (use eager loading / `selectinload`)
- Use connection pooling

## Implementation Checklist

1. **Schema phase**: Define/update JSON Schema, review relationships, define indexes and constraints
2. **Migration phase**: Create migration file, test up and down, verify data integrity
3. **Code phase**: Create/update SQLAlchemy model, repository, data validation
4. **Test phase**: Test CRUD operations, constraints, edge cases

## References
- [Data Models](docs/04-DATA-MODELS.md)
- [JSON Schemas](specs/data/schemas/)
- [Architecture](docs/02-ARCHITECTURE.md)
