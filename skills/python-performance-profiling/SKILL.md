---
name: python-performance-profiling
description: "Find the slow part with evidence before optimizing."
---

# Python Performance Profiling

Find the slow part with evidence before optimizing.

## Workflow

1. Profile with cProfile or py-spy on realistic data before changing any code.
2. Fix algorithmic problems first; a better data structure beats micro tuning.
3. Cache expensive pure computations with functools.lru_cache where inputs repeat.
4. Move blocking IO to async or threads only when waiting, not computing, is the bottleneck.
5. Re-measure after each change and keep the numbers with the commit.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in Python code or commit them to a repository; read them from the environment or a secret manager.
- Document what was actually done, with dates and versions, so results stay reproducible.
