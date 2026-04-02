# Engineering Principles

Core principles that apply to all engineering work in this repository.

## Simplicity First

Prefer the simplest solution that solves the problem:

- Avoid over-engineering for requirements that do not yet exist (YAGNI).
- Choose boring technology when it is sufficient.
- Reduce the number of moving parts before adding new ones.

## Don't Repeat Yourself (DRY)

- Extract shared logic into utilities, skills, or helpers.
- Reference existing skills and agents rather than duplicating their guidance.
- A single authoritative source beats multiple near-identical copies.

## Single Responsibility

- Each file, function, agent, and skill should have one clear purpose.
- If a file handles more than one concern, split it.
- 200–400 lines is a healthy file size; 800 lines is the hard ceiling.

## Fail Fast

- Validate inputs at system boundaries and reject invalid state immediately.
- Surface errors with enough context to act on them.
- Never silently continue past an unrecoverable state.

## Reversibility

- Prefer reversible changes over irreversible ones.
- Use feature flags, migrations with rollback, and branch isolation for risky changes.
- Document how to undo significant changes.

## Measurability

- Define success criteria before starting implementation.
- Track the metrics that matter: completion rate, cost per task, pass@k.
- A change without a measurable outcome is speculative — add an eval or a test.

## Complexity Budget

Every system has a complexity budget. Spend it deliberately:

- New abstractions must justify their cost with clear reuse.
- Remove abstractions that are no longer earning their keep.
- When in doubt, flatten rather than layer.
