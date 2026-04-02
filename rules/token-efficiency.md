# Token Efficiency

Guidelines for managing context and token budgets in AI-assisted workflows.

## Context Window Rules

- Stay out of the last **20%** of the context window for large refactoring or multi-file features.
- For simple, single-file tasks, higher context utilization is acceptable.
- Compact context at phase boundaries (e.g., after planning, before implementation), not at arbitrary token thresholds.

## System Prompt Hygiene

- Keep the system prompt minimal and invariant — avoid inlining large documents.
- Move reference material into skills that are loaded on demand.
- Prefer file paths over inlining long file contents when the agent can read the file itself.
- Remove outdated or redundant instructions rather than accumulating them.

## Skill Loading Strategy

Load skills lazily:

1. Identify the active task domain.
2. Load only the skills relevant to that domain.
3. Unload (stop referencing) skills once their phase is complete.

Loading five skills at once to "be safe" wastes context budget on irrelevant guidance.

## Prompt Patterns

Efficient prompts:

- State the goal, constraints, and expected output format — nothing more.
- Use numbered lists for multi-step instructions (easier to reference and skip completed steps).
- Avoid restating context the model already has.

Inefficient prompts:

- Repeating rules the model already knows from the system prompt.
- Including full file contents when line numbers and a grep result would suffice.
- Over-specifying implementation details when the model should reason them out.

## Model Tier Alignment

Match token budget expectations to model tier:

| Tier | Context Sensitivity | Guidance |
|------|-------------------|---------|
| Haiku | Low | Short, direct prompts. Mechanical tasks. |
| Sonnet | Medium | Standard prompts with relevant context. |
| Opus | High | Richer context acceptable; thinking tokens reserved for reasoning. |

## Session Persistence

Use `/save-session` and `/resume-session` to preserve progress across context resets:

- Save before approaching 80% context utilization.
- Resume with a concise state summary, not a full session replay.
- Use `nanoclaw-repl` skill for REPL-style persistent sessions.

## Anti-Patterns

- Inlining entire file trees when only a few files are relevant.
- Reloading the same skill multiple times in one session.
- Using Opus for tasks that Haiku handles correctly (cost and latency waste).
- Allowing a loop to continue without checkpointing when context is near capacity.
