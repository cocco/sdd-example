---
name: backend
description: "Python/FastAPI backend patterns for files in src/handlers, src/services, src/models, src/repositories, src/schemas, src/middleware, src/utils, and .py files"
user-invocable: false
disable-model-invocation: false
---

# Backend Development

## Architecture Patterns

- **Service layer**: All business logic goes through services, never in handlers
- **Repository pattern**: All database access goes through repositories
- **Spec-first**: Read OpenAPI spec (`specs/api/openapi/`) and JSON Schema (`specs/data/schemas/`) before implementing

## Code Patterns

### Service Layer
```python
class UserService:
    def __init__(self, repo: UserRepository):
        self.repo = repo

    async def create_user(self, data: CreateUserRequest) -> User:
        # Business logic here
        return await self.repo.create(data)
```

### Repository Pattern
```python
class UserRepository:
    async def find_by_id(self, id: UUID) -> User | None:
        return await self.db.get(User, id)
```

### Error Handling
```python
class AppError(Exception):
    def __init__(self, code: str, message: str, status: int = 400):
        self.code = code
        self.message = message
        self.status = status
```

## Implementation Checklist

1. **Read specs**: OpenAPI spec in `specs/api/openapi/`, data models in `specs/data/schemas/`
2. **Create/update files**: Pydantic schemas -> SQLAlchemy models -> repository -> service -> handler -> register routes
3. **Test**: Unit tests for services, integration tests for handlers, contract tests against OpenAPI spec
4. **Validate**: Request/response payloads match OpenAPI spec

## Don't
- Put business logic in handlers
- Access the database directly from handlers
- Skip input validation
- Return untyped responses

## References
- [Architecture](docs/02-ARCHITECTURE.md)
- [API Spec](docs/03-API-SPECIFICATION.md)
- [OpenAPI Specs](specs/api/openapi/)
