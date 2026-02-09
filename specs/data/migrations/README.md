# Database Migrations

This directory contains database migration files.

## Convention

Migration files should follow this naming pattern:

```
YYYYMMDDHHMMSS_description.sql
```

Example:
```
20240115120000_create_users_table.sql
20240115120001_create_orders_table.sql
20240115120002_create_products_table.sql
```

## Running Migrations

```bash
# Run all pending migrations
npm run db:migrate

# Rollback last migration
npm run db:rollback

# Reset database (drop + recreate + migrate)
npm run db:reset
```

## References

- [Data Models](../../docs/04-DATA-MODELS.md)
- [JSON Schemas](../schemas/)
