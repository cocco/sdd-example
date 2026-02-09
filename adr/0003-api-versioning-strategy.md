# ADR-0003: URL Path Versioning for APIs

**Status**: Accepted
**Date**: YYYY-MM-DD
**Author**: [Name]

## Context

We need a strategy for versioning our public APIs to allow backward-incompatible changes without breaking existing clients.

## Decision

Use URL path versioning (`/api/v1/`, `/api/v2/`) with a 6-month deprecation policy.

## Consequences

### Positive
- Clear and explicit version in every request
- Easy to route different versions
- Simple for API consumers to understand
- Easy to deprecate old versions

### Negative
- URL changes between versions
- May lead to code duplication between versions

### Neutral
- Requires version management documentation

## Alternatives Considered

### Alternative 1: Header-based versioning
- **Pros**: Clean URLs, no URL changes
- **Cons**: Less visible, harder to test in browser
- **Why rejected**: Less discoverable for API consumers

### Alternative 2: Query parameter versioning
- **Pros**: Simple to implement
- **Cons**: Optional parameter can lead to ambiguity
- **Why rejected**: Not a standard REST practice

## References

- [API Specification](../docs/03-API-SPECIFICATION.md)
- [Architecture Document](../docs/02-ARCHITECTURE.md)
