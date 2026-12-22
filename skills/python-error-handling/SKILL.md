---
name: python-error-handling
description: "Handle errors so failures are visible and recoverable."
---

# Python Error Handling

Handle errors so failures are visible and recoverable.

## Workflow

1. Catch specific exceptions, never bare except that also swallows KeyboardInterrupt.
2. Let unexpected errors crash loudly in development; convert only known failures into messages.
3. Chain exceptions with raise ... from e so the original cause stays in the traceback.
4. Clean up files, sockets, and locks with context managers instead of manual close calls.
5. Log the exception with context once, at the layer that decides what to do about it.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in Python code or commit them to a repository; read them from the environment or a secret manager.
- Document what was actually done, with dates and versions, so results stay reproducible.
