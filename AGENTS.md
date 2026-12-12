# AGENTS.md

## Git commits
- keep commit messages brief
- use lower-case only
- avoid prefixes like `feat:` or `fix:`
- target length: 3-8 words

## Engineering principles
- Prefer the simplest correct solution that satisfies the requirements.
- Favor straightforward control flow and readable code over elaborate abstractions.
- Introduce abstractions only when they meaningfully reduce complexity or duplication.
- Avoid speculative generalization, premature optimization, and unnecessary dependencies.
- Account for the actual deployment environment rather than hypothetical environments.
- Keep validation, error handling, and defensive programming proportionate to the operational risks.
- Do not introduce functionality or accommodate hypothetical edge cases beyond the requirements unless necessary for correctness or safety.
- Prefer existing language features, tools, and libraries over custom implementations.

## Editing constraints
- Make the minimal set of changes required to solve the problem.
- Do not modify unrelated code or refactor existing logic unless required for correctness, clarity, or safety.
- Prefer localized changes; avoid touching multiple files or functions unless necessary.
- If a change expands beyond the immediate scope, pause and explain why before proceeding.

## Tests and examples
- use generic placeholder names in tests, fixtures, factories, seeds, and examples
- prefer names like `Test User` instead of real personal names
