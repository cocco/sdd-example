# API Specification Overview

**Version**: 1.0
**Last Updated**: YYYY-MM-DD
**Base URL**: `https://api.example.com/v1`

## Introduction

This document provides an overview of all APIs. For machine-readable specs, see `/specs/api/openapi/`.

## Authentication

All API requests require authentication via JWT token:

```http
Authorization: Bearer <token>
```

## API Endpoints

### User Management

| Endpoint | Method | Description | Spec |
|----------|--------|-------------|------|
| `/users` | GET | List users | [users.openapi.yaml](../specs/api/openapi/users.openapi.yaml) |
| `/users` | POST | Create user | [users.openapi.yaml](../specs/api/openapi/users.openapi.yaml) |
| `/users/{id}` | GET | Get user | [users.openapi.yaml](../specs/api/openapi/users.openapi.yaml) |
| `/users/{id}` | PUT | Update user | [users.openapi.yaml](../specs/api/openapi/users.openapi.yaml) |
| `/users/{id}` | DELETE | Delete user | [users.openapi.yaml](../specs/api/openapi/users.openapi.yaml) |

### Order Management

| Endpoint | Method | Description | Spec |
|----------|--------|-------------|------|
| `/orders` | GET | List orders | [orders.openapi.yaml](../specs/api/openapi/orders.openapi.yaml) |
| `/orders` | POST | Create order | [orders.openapi.yaml](../specs/api/openapi/orders.openapi.yaml) |

## Common Patterns

### Pagination

All list endpoints support pagination:

```http
GET /users?page=1&limit=20
```

**Response**:
```json
{
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100
  }
}
```

### Error Responses

All errors follow this format:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message",
    "details": {}
  }
}
```

**Common Error Codes**:
- `VALIDATION_ERROR` (400)
- `UNAUTHORIZED` (401)
- `FORBIDDEN` (403)
- `NOT_FOUND` (404)
- `CONFLICT` (409)
- `INTERNAL_ERROR` (500)

### Rate Limiting

- **Rate**: 1000 requests/hour
- **Headers**:
  - `X-RateLimit-Limit: 1000`
  - `X-RateLimit-Remaining: 999`
  - `X-RateLimit-Reset: 1640995200`

## Webhooks

Event notifications are sent via webhooks. See [Event Specifications](../specs/events/).

## SDKs

- JavaScript: `npm install @company/api-client`
- Python: `pip install company-api-client`

## Testing

### Sandbox Environment
- **URL**: `https://sandbox-api.example.com/v1`
- **Auth**: Test credentials in developer portal

### Mock Server
```bash
npm run mock:api
# Server runs on http://localhost:4010
```

## Versioning

- **Current**: v1
- **Strategy**: URL path versioning (`/v1/`, `/v2/`)
- **Deprecation**: 6 months notice before removal

## References

- Full OpenAPI specs: `/specs/api/openapi/`
- Postman Collection: [Link]
- API Playground: [Link]

---
*Machine-readable specs are the source of truth. This document is a human-readable summary.*
