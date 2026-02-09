# Data Models

**Version**: 1.0
**Last Updated**: YYYY-MM-DD
**Status**: [Draft | Active | Deprecated]

## Overview

This document describes the data models used in the system. For machine-readable schemas, see `/specs/data/schemas/`.

## Entity Relationship Diagram

```
┌──────────┐       ┌──────────┐       ┌──────────┐
│  Users   │──1:N──│  Orders  │──N:M──│ Products │
└──────────┘       └──────────┘       └──────────┘
```

## Core Models

### User

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | UUID | Yes | Primary key |
| email | String | Yes | Unique email address |
| name | String | Yes | Display name |
| role | Enum | Yes | user, admin |
| created_at | Timestamp | Yes | Creation timestamp |
| updated_at | Timestamp | Yes | Last update timestamp |

**Schema**: [user.schema.json](../specs/data/schemas/user.schema.json)

### Order

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | UUID | Yes | Primary key |
| user_id | UUID | Yes | Foreign key to users |
| status | Enum | Yes | pending, confirmed, shipped, delivered |
| total | Decimal | Yes | Order total |
| created_at | Timestamp | Yes | Creation timestamp |

**Schema**: [order.schema.json](../specs/data/schemas/order.schema.json)

### Product

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | UUID | Yes | Primary key |
| name | String | Yes | Product name |
| price | Decimal | Yes | Unit price |
| stock | Integer | Yes | Available quantity |
| created_at | Timestamp | Yes | Creation timestamp |

**Schema**: [product.schema.json](../specs/data/schemas/product.schema.json)

## Indexes

| Table | Index | Columns | Type |
|-------|-------|---------|------|
| users | idx_users_email | email | Unique |
| orders | idx_orders_user_id | user_id | B-tree |
| orders | idx_orders_status | status | B-tree |
| products | idx_products_name | name | B-tree |

## Migrations

Migration files are stored in `/specs/data/migrations/`. See [Migrations README](../specs/data/migrations/README.md).

## Data Validation Rules

### User
- Email must be valid format
- Name must be 1-255 characters
- Role must be one of: user, admin

### Order
- Status transitions: pending -> confirmed -> shipped -> delivered
- Total must be >= 0

### Product
- Price must be > 0
- Stock must be >= 0

## References

- [JSON Schemas](../specs/data/schemas/)
- [Architecture](./02-ARCHITECTURE.md)
- [API Specification](./03-API-SPECIFICATION.md)

---
*Machine-readable schemas in `/specs/data/schemas/` are the source of truth.*
