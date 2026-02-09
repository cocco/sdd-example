# Event Specifications

This directory contains AsyncAPI specifications for system events.

## Event Specs

| Spec | Description |
|------|-------------|
| [user-events.asyncapi.yaml](./user-events.asyncapi.yaml) | User lifecycle events |
| [order-events.asyncapi.yaml](./order-events.asyncapi.yaml) | Order lifecycle events |

## Event Types

### User Events
- `user.created` - New user account created
- `user.updated` - User profile updated
- `user.deleted` - User account deleted

### Order Events
- `order.placed` - New order placed
- `order.confirmed` - Order confirmed
- `order.shipped` - Order shipped
- `order.cancelled` - Order cancelled

## Event Format

All events follow a standard envelope:

```json
{
  "event_id": "uuid",
  "event_type": "domain.action",
  "timestamp": "ISO 8601",
  "data": {}
}
```

## References

- [Architecture - Event Architecture](../../docs/02-ARCHITECTURE.md#event-architecture)
- [API Specification](../../docs/03-API-SPECIFICATION.md)
