---
name: fix-bug
description: "Step-by-step workflow for investigating and fixing a bug"
user-invocable: true
disable-model-invocation: true
---

# Fix Bug

Follow these steps to investigate and fix a bug.

## Step 1: Gather Bug Details

Ask the user for:
- Summary of the bug
- Steps to reproduce
- Expected vs actual behavior
- Affected area (component, endpoint, feature)
- Error messages if applicable

## Step 2: Investigate Root Cause

- Read the relevant spec (`specs/api/openapi/` or `specs/data/schemas/`) to understand expected behavior
- Read the source code in the affected area
- Trace the data flow to identify where behavior diverges from the spec
- Check for known gotchas (see `CLAUDE.md` gotchas section)

## Step 3: Present Findings

Tell the user:
- The root cause of the bug
- Which files need to change
- The proposed fix approach

Get user approval before proceeding.

## Step 4: Implement the Fix

- Make the minimal change needed to fix the bug
- Ensure the fix aligns with the relevant spec

## Step 5: Add Regression Test

- Write a test that reproduces the original bug
- Confirm the test passes with the fix applied
- Confirm the test would fail without the fix

## Step 6: Verify

- Run all existing tests and confirm none are broken
- Confirm behavior now matches the spec
