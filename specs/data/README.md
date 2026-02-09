# Data Specifications

This directory contains data model specifications and database migration files.

## Structure

```
data/
├── schemas/          # JSON Schema definitions
│   ├── user.schema.json
│   ├── order.schema.json
│   └── product.schema.json
├── migrations/       # Database migration files
│   └── README.md
└── README.md
```

## JSON Schemas

Schemas define the structure and validation rules for data models:

| Schema | Description |
|--------|-------------|
| [user.schema.json](./schemas/user.schema.json) | User data model |
| [order.schema.json](./schemas/order.schema.json) | Order data model |
| [product.schema.json](./schemas/product.schema.json) | Product data model |

## Usage

These schemas are used for:
- Input validation
- Database schema generation
- API response validation
- Documentation

## References

- [Data Models Documentation](../../docs/04-DATA-MODELS.md)
- [API Specifications](../api/)
