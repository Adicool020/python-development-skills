---
name: dataclasses-and-models
description: "Model records explicitly instead of passing loose dicts around."
---

# Dataclasses and Data Models

Model records explicitly instead of passing loose dicts around.

## Workflow

1. Use dataclasses for internal records and validate at the boundary where data enters.
2. Make fields immutable with frozen=True when the record should never change.
3. Give defaults via field(default_factory=...) for mutable values, never a shared list.
4. Convert to and from dicts or JSON in one place so the shape has a single owner.
5. Add __post_init__ checks for invariants the type system cannot express.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in Python code or commit them to a repository; read them from the environment or a secret manager.
- Document what was actually done, with dates and versions, so results stay reproducible.
