---
name: api-design
description: "Spec-first API design workflow for files in specs/api/openapi/, API endpoints, and error handling patterns"
user-invocable: false
disable-model-invocation: false
---

# API Design & Implementation

## Spec-First Workflow

1. **Define** the endpoint in OpenAPI spec (`specs/api/openapi/`)
2. **Validate** the spec (`npm run spec:validate`)
3. **Implement** the endpoint
4. **Test** against the spec

## API Design Rules

- Plural nouns for resources: `/users`, `/orders`
- HTTP verbs: GET (read), POST (create), PUT (update), DELETE (remove)
- Path params for resource IDs: `/users/{id}`
- Query params for filtering: `/users?role=admin`
- Consistent error format across all endpoints

## Adding a New Endpoint

1. **Update OpenAPI Spec** (`specs/api/openapi/`)
   ```yaml
   paths:
     /new-resource:
       get:
         summary: List resources
         operationId: listResources
         responses:
           '200':
             description: Successful response
   ```
2. **Validate spec**: `npm run spec:validate`
3. **Create handler** -> **Add route** -> **Write contract test**

## Modifying an Existing Endpoint

1. Update the OpenAPI spec first
2. Update the implementation to match
3. Update tests
4. Verify contract tests pass

## Error Response Format

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message",
    "details": {}
  }
}
```

## Implementation Checklist

1. **Spec phase**: Define endpoint, request/response schemas, error responses in OpenAPI -> validate
2. **Code phase**: Create/update handler, service, input validation, error handling
3. **Test phase**: Contract tests, integration tests, error cases, edge cases

## References
- [API Specification](docs/03-API-SPECIFICATION.md)
- [OpenAPI Specs](specs/api/openapi/)
- [Architecture](docs/02-ARCHITECTURE.md)
