# ADR-0002: Event-Driven Architecture for Service Communication

**Status**: Accepted
**Date**: YYYY-MM-DD
**Author**: [Name]

## Context

As the system grows, services need to communicate with each other. We need a pattern that allows loose coupling and scalability.

## Decision

Use event-driven architecture with a message queue for inter-service communication.

## Consequences

### Positive
- Loose coupling between services
- Better scalability and resilience
- Enables async processing
- Natural audit trail via events

### Negative
- Added complexity (message broker infrastructure)
- Eventual consistency (not immediate)
- Debugging distributed flows is harder

### Neutral
- Requires event schema management (AsyncAPI specs)

## Alternatives Considered

### Alternative 1: Synchronous REST calls
- **Pros**: Simple, immediate response
- **Cons**: Tight coupling, cascading failures
- **Why rejected**: Does not scale well with growing service count

### Alternative 2: GraphQL Federation
- **Pros**: Unified API, strong typing
- **Cons**: Complex setup, single point of failure
- **Why rejected**: Overkill for our current needs

## References

- [Event Specifications](../specs/events/)
- [Architecture Document](../docs/02-ARCHITECTURE.md)
