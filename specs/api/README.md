# API Specifications

This directory contains machine-readable API specifications.

## OpenAPI Specs

| Spec | Description |
|------|-------------|
| [users.openapi.yaml](./openapi/users.openapi.yaml) | User management endpoints |
| [orders.openapi.yaml](./openapi/orders.openapi.yaml) | Order management endpoints |
| [products.openapi.yaml](./openapi/products.openapi.yaml) | Product management endpoints |

## Usage

These specs are the **source of truth** for API contracts. Use them to:
- Generate API clients
- Validate request/response payloads
- Run contract tests
- Generate API documentation

## Validation

```bash
npm run spec:validate
```

## References

- [API Specification Overview](../../docs/03-API-SPECIFICATION.md)
- [Architecture](../../docs/02-ARCHITECTURE.md)
