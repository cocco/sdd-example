---
name: refactor
description: "Step-by-step workflow for refactoring code safely"
user-invocable: true
disable-model-invocation: true
---

# Refactor

Follow these steps to refactor code safely while preserving existing behavior.

## Step 1: Understand the Scope

Ask the user for:
- What area to refactor (component, module, service)
- What's wrong with the current implementation
- What the desired state looks like
- Why this refactoring is needed

## Step 2: Read Context

- Read `docs/02-ARCHITECTURE.md` for architectural patterns
- Read the current implementation thoroughly
- Read existing tests for the affected code
- Identify the public API / interface that must be preserved

## Step 3: Plan the Refactoring

Present a plan covering:
- Files to modify
- The approach (incremental steps)
- What behavior will remain unchanged
- Any risks or trade-offs

Get user approval before proceeding.

## Step 4: Implement Incrementally

- Make changes in small, testable increments
- Run tests after each increment to catch regressions early
- Follow project conventions and patterns
- Maintain API compatibility

## Step 5: Update Tests

- Update tests only if the internal structure changed (not behavior)
- Add tests for any previously untested paths discovered during refactoring
- Do not change what tests assert, only how they set up

## Step 6: Verify

- Run all tests and confirm they pass
- Confirm no functional changes were introduced
- Confirm code follows project patterns
