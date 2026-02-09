# Development Guide

**Version**: 1.0
**Last Updated**: YYYY-MM-DD

## Overview

This guide covers everything a developer needs to get started and be productive on this project.

## Prerequisites

- [Language/Runtime]: version X.X
- [Database]: version X.X
- [Cache]: version X.X
- Docker & Docker Compose
- Git

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <project-name>
```

### 2. Install Dependencies

```bash
# Backend
pip install -r requirements.txt

# Frontend
npm install
```

### 3. Environment Setup

```bash
cp .env.example .env
# Edit .env with your local configuration
```

### 4. Start Development Services

```bash
docker-compose up -d  # Database, Redis, etc.
```

### 5. Run the Application

```bash
# Backend
python -m uvicorn main:app --reload

# Frontend
npm run dev
```

### 6. Verify Setup

```bash
# Run tests
npm test

# Check API health
curl http://localhost:8000/health
```

## Development Workflow

### Branch Strategy
- `main`: Production-ready code
- `develop`: Integration branch
- `feature/*`: New features
- `fix/*`: Bug fixes
- `hotfix/*`: Production hotfixes

### Commit Convention
```
type(scope): description

Types: feat, fix, docs, style, refactor, test, chore
Example: feat(users): add profile update endpoint
```

### Pull Request Process
1. Create feature branch from `develop`
2. Implement changes
3. Write/update tests
4. Create PR with description
5. Pass CI checks
6. Get code review approval
7. Merge to `develop`

## Project Structure

```
src/
├── handlers/     # HTTP request handlers
├── services/     # Business logic
├── models/       # Data models
├── middleware/    # HTTP middleware
├── utils/        # Shared utilities
└── tests/        # Test files
```

## Testing

### Running Tests

```bash
# All tests
npm test

# Unit tests only
npm run test:unit

# Integration tests
npm run test:integration

# With coverage
npm run test:coverage
```

### Writing Tests
- Unit tests for business logic
- Integration tests for API endpoints
- Contract tests against OpenAPI specs
- See [Testing Skill](../.ai/skills/TESTING-SKILL.md)

## Code Quality

### Linting

```bash
# Run linter
npm run lint

# Auto-fix
npm run lint:fix
```

### Formatting

```bash
npm run format
```

## Debugging

### Common Issues
1. **Database connection fails**: Check Docker is running
2. **Port already in use**: Check for conflicting processes
3. **Tests failing**: Ensure test database is seeded

### Useful Commands

```bash
# Check service health
curl http://localhost:8000/health

# View logs
docker-compose logs -f

# Reset database
npm run db:reset
```

## References

- [Architecture](./02-ARCHITECTURE.md) - System design
- [API Specification](./03-API-SPECIFICATION.md) - API contracts
- [Conventions](../.ai/context/CONVENTIONS.md) - Coding standards
- [Tech Stack](../.ai/context/TECH-STACK.md) - Technologies used

---
*If something is missing from this guide, please update it!*
