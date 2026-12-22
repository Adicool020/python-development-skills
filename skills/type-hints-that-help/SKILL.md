---
name: type-hints-that-help
description: "Use type hints where they catch real mistakes, not everywhere for show."
---

# Type Hints That Help

Use type hints where they catch real mistakes, not everywhere for show.

## Workflow

1. Annotate function signatures first; that is where callers and tools gain the most.
2. Use Optional and Union honestly instead of hiding None cases.
3. Run a type checker in CI and fix new errors instead of silencing them.
4. Prefer concrete collection types like list[str] over bare list when the element type matters.
5. Do not let annotations drift from behavior; a wrong hint is worse than none.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in Python code or commit them to a repository; read them from the environment or a secret manager.
- Document what was actually done, with dates and versions, so results stay reproducible.
