---
name: implement-feature
description: "Step-by-step workflow for implementing a new feature following SDD"
user-invocable: true
disable-model-invocation: true
---

# Implement Feature

Follow these steps to implement a new feature using the spec-driven development workflow.

## Step 1: Gather Requirements

Ask the user for the following information:
- Feature name and description
- Relevant PRD section (check `docs/01-PRD.md`)
- Which layers are involved (backend, frontend, or both)

## Step 2: Read Specifications

Read the relevant specs before writing any code:
- OpenAPI spec in `specs/api/openapi/` for API contracts
- JSON Schema in `specs/data/schemas/` for data models
- Event specs in `specs/events/` if applicable
- PRD in `docs/01-PRD.md` for user stories and acceptance criteria

If specs don't exist yet, ask the user whether to create them first.

## Step 3: Plan the Implementation

Present a plan covering:
- Files to create or modify
- Data flow through the layers (handler -> service -> repository)
- Any new dependencies or migrations needed

Get user approval before proceeding.

## Step 4: Implement Backend (if applicable)

Follow the order: Pydantic schemas -> SQLAlchemy models -> repository -> service -> handler -> register routes.

Validate that request/response payloads match the OpenAPI spec.

## Step 5: Implement Frontend (if applicable)

Follow the order: Types -> API hooks -> store updates -> page component -> feature components -> routing.

Handle loading, error, and empty states.

## Step 6: Write Tests

- Contract tests validating against OpenAPI spec
- Unit tests for business logic (services)
- Integration tests for endpoints
- Component tests for frontend

## Step 7: Verify

- Run all tests and confirm they pass
- Confirm implementation matches the spec
- Review acceptance criteria from the PRD
