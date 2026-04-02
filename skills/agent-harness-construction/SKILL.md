---
name: agent-harness-construction
description: Design and optimize AI agent action spaces, tool definitions, and observation formatting for higher completion rates.
origin: ECC
---

# Agent Harness Construction

Use this skill when you are improving how an agent plans, calls tools, recovers from errors, and converges on completion.

## Core Model

Agent output quality is constrained by:
1. Action space quality
2. Observation quality
3. Recovery quality
4. Context budget quality

## Model Selection

Choose the right model tier before building or optimizing a harness:

| Tier | Model | Use For |
|------|-------|---------|
| Light | Haiku 4.5 | Worker agents, deterministic checks, mechanical transforms |
| Standard | Sonnet 4.6 | Orchestration, code generation, harness configuration |
| Deep | Opus 4.5 | Architectural decisions, ambiguous requirements |

Route with `/model-route` when unsure. Default to Sonnet for harness work.

## Skill Utilization

Load complementary skills at the right phase:

| Phase | Skill to Load |
|-------|--------------|
| Baseline measurement | `eval-harness` |
| Loop design | `continuous-agent-loop` |
| Orchestration | `dmux-workflows` |
| Security validation | `security-review` |
| Score reporting | run `/harness-audit` |

Load skills lazily — only when entering the relevant phase.

## Action Space Design

1. Use stable, explicit tool names.
2. Keep inputs schema-first and narrow.
3. Return deterministic output shapes.
4. Avoid catch-all tools unless isolation is impossible.

## Granularity Rules

- Use micro-tools for high-risk operations (deploy, migration, permissions).
- Use medium tools for common edit/read/search loops.
- Use macro-tools only when round-trip overhead is the dominant cost.

## Observation Design

Every tool response should include:
- `status`: success|warning|error
- `summary`: one-line result
- `next_actions`: actionable follow-ups
- `artifacts`: file paths / IDs

## Error Recovery Contract

For every error path, include:
- root cause hint
- safe retry instruction
- explicit stop condition

## Context Budgeting

1. Keep system prompt minimal and invariant.
2. Move large guidance into skills loaded on demand.
3. Prefer references to files over inlining long documents.
4. Compact at phase boundaries, not arbitrary token thresholds.

## Complexity Budget

Before adding a new abstraction, ask:
- Does it replace something or does it add a new layer?
- Will it be reused at least three times?
- Is there a simpler solution that covers 80% of the need?

Flatten rather than layer when in doubt.

## Architecture Pattern Guidance

- ReAct: best for exploratory tasks with uncertain path.
- Function-calling: best for structured deterministic flows.
- Hybrid (recommended): ReAct planning + typed tool execution.

## Benchmarking

Track:
- completion rate
- retries per task
- pass@1 and pass@3
- cost per successful task

## Anti-Patterns

- Too many tools with overlapping semantics.
- Opaque tool output with no recovery hints.
- Error-only output without next steps.
- Context overloading with irrelevant references.
- Loading all skills at session start instead of on demand.
- Using Opus for tasks Haiku handles correctly.
