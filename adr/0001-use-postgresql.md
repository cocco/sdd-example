# ADR-0001: Use PostgreSQL as Primary Database

**Status**: Accepted
**Date**: YYYY-MM-DD
**Author**: [Name]

## Context

We need a reliable, scalable relational database for our application. The application requires ACID transactions, complex queries, and JSON support.

## Decision

Use PostgreSQL 15 as the primary database.

## Consequences

### Positive
- Mature, battle-tested database
- Excellent JSON support (JSONB)
- Strong ecosystem and tooling
- Free and open source
- Excellent performance for complex queries

### Negative
- Requires more operational overhead than managed NoSQL
- Horizontal scaling requires additional tooling (Citus, read replicas)

### Neutral
- Team has experience with PostgreSQL

## Alternatives Considered

### Alternative 1: MySQL
- **Pros**: Wide adoption, good performance
- **Cons**: Weaker JSON support, fewer advanced features
- **Why rejected**: PostgreSQL has better feature set for our needs

### Alternative 2: MongoDB
- **Pros**: Flexible schema, horizontal scaling
- **Cons**: Weaker consistency guarantees, less suitable for relational data
- **Why rejected**: Our data is inherently relational

## References

- [Architecture Document](../docs/02-ARCHITECTURE.md)
