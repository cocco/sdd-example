# Third-Party Integration: [Service Name]

**Version**: 1.0
**Last Updated**: YYYY-MM-DD
**Status**: [Planning | Active | Deprecated]

## Overview

[Description of the third-party service and why we integrate with it]

## Authentication

- **Method**: [API Key / OAuth / etc.]
- **Credentials**: Stored in [environment variables / secrets manager]

## Endpoints Used

| Endpoint | Method | Purpose |
|----------|--------|---------|
| [URL] | GET | [Description] |
| [URL] | POST | [Description] |

## Data Mapping

| Our Field | Their Field | Notes |
|-----------|-------------|-------|
| user.email | contact.email_address | Direct mapping |
| user.name | contact.full_name | Direct mapping |

## Error Handling

| Error Code | Meaning | Our Response |
|------------|---------|-------------|
| 429 | Rate limited | Retry with backoff |
| 500 | Server error | Retry 3 times, then alert |

## Rate Limits

- [X] requests per [time period]
- Retry strategy: exponential backoff

## References

- [External API Documentation](https://example.com/docs)
- [Architecture](../../docs/02-ARCHITECTURE.md)
