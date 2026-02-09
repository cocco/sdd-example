---
name: testing
description: "Test patterns and organization for files in tests/, test files, and testing workflows"
user-invocable: false
disable-model-invocation: false
---

# Testing

## Test Organization

```
tests/
├── unit/           # Isolated, no external dependencies
├── integration/    # With database, APIs
├── contract/       # Against OpenAPI specs
├── fixtures/       # Test data and fixtures
└── conftest.py     # Shared test configuration
```

## Naming

- Test files: `test_{module_name}.py` / `{component}.test.tsx`
- Test functions: `test_{behavior_description}`
- Fixtures: `{entity}_fixture`

## Test Patterns

### Unit Test
```python
def test_create_user_validates_email():
    service = UserService(mock_repo)
    invalid_data = {"email": "not-an-email", "name": "Test"}
    with pytest.raises(ValidationError):
        service.create_user(invalid_data)
```

### Integration Test
```python
async def test_create_user_endpoint(client, db):
    payload = {"email": "test@example.com", "name": "Test", "password": "secure123"}
    response = await client.post("/users", json=payload)
    assert response.status_code == 201
    assert response.json()["email"] == "test@example.com"
```

### Contract Test
```python
def test_user_response_matches_spec(openapi_spec):
    response = client.get("/users/123")
    openapi_spec.validate_response(response)
```

## Running Tests

```bash
pytest                                    # All tests
pytest tests/unit/                        # Unit tests only
pytest tests/integration/                 # Integration tests
pytest tests/contract/                    # Contract tests
pytest --cov=src --cov-report=html        # With coverage
```

## Implementation Checklist

1. **Identify test types**: Unit (business logic), integration (endpoints), contract (API compliance)
2. **Write tests**: Follow AAA pattern (Arrange, Act, Assert); cover happy path, error cases, edge cases
3. **Verify**: All tests pass, coverage >= 80%, contract tests validate against spec

## Don't
- Test implementation details
- Share state between tests
- Skip error case testing
- Write tests without assertions

## References
- [Development Guide](docs/08-DEVELOPMENT-GUIDE.md)
- [API Specification](docs/03-API-SPECIFICATION.md)
- [OpenAPI Specs](specs/api/openapi/)
