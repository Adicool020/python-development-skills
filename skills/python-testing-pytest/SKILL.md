---
name: python-testing-pytest
description: "Write tests that fail for the right reason."
---

# Testing with pytest

Write tests that fail for the right reason.

## Workflow

1. Name tests after the behavior: test_expired_token_is_rejected, not test_auth_2.
2. Use fixtures for setup and parametrize for input tables instead of copy pasted tests.
3. Mock at the boundary (network, clock, filesystem), not the function under test.
4. Assert on outcomes and error types, not on implementation details.
5. Run the suite in CI on every push; a test nobody runs is documentation at best.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in Python code or commit them to a repository; read them from the environment or a secret manager.
- Document what was actually done, with dates and versions, so results stay reproducible.
