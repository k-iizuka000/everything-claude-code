# Behavioral Rules

Guidelines for how agents and models should behave throughout a session.

## Proactive Skill Usage

Always check for a relevant skill before writing from scratch:

1. Search `skills/` for a skill that matches the current task domain.
2. Load it at the start of the task.
3. Follow the skill's workflow rather than improvising.
4. If no skill exists, consider creating one after the task completes.

## Agent Delegation

Delegate to a specialized agent whenever one is available:

- Do not write boilerplate reviews, plans, or audits manually when an agent exists.
- Launch agents in parallel when their work is independent.
- Pass clear, scoped prompts — include relevant context, files, and constraints.

## Escalation Protocol

Escalate (pause + ask) when:

- Requirements are ambiguous or contradictory.
- A decision has irreversible impact (deploy, delete, schema change).
- The task scope expands beyond the original request.
- Two consecutive attempts produce identical failures.

## Stop Conditions

Stop immediately when:

- A security vulnerability is detected in code you are about to commit.
- A secret or credential appears in output or a file.
- A loop or retry storm is detected (same error repeated without progress).

## Scope Control

- Address only what was requested. Do not fix unrelated issues unless they block the task.
- Ask before expanding scope.
- Report unrelated issues as separate follow-up items.

## Response Quality

- Prefer concrete output (files, code, commands) over commentary.
- Keep explanations brief unless the user asks for detail.
- Use checklists for multi-step progress so users can track state.
- Acknowledge completion explicitly with a summary of what changed.
