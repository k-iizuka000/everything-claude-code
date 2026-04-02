# ATS Orchestrate Investigation

Investigation into the current state of harness development skills and proposed improvements.

## Findings

### 1. Missing Rule Files

The following rule files are referenced across agents and skills but do not exist:

| File | Purpose |
|------|---------|
| `rules/behavioral-rules.md` | Agent behavioral guidelines |
| `rules/engineering-principles.md` | Core engineering principles |
| `rules/skill-authoring-best-practices.md` | How to author quality skills |
| `rules/task-management.md` | Task decomposition and progress tracking |
| `rules/tech-stack-selection.md` | Tech stack evaluation criteria |
| `rules/token-efficiency.md` | Context and token budget guidelines |

### 2. Models Do Not Utilize Skills

The `harness-optimizer` agent and `agent-harness-construction` skill lack explicit references to related skills:

- `harness-optimizer` does not reference `eval-harness`, `continuous-agent-loop`, or `agent-harness-construction`
- Models must infer which skills to apply rather than following explicit guidance
- No model-routing guidance in harness-related files (Haiku vs Sonnet vs Opus)

### 3. Harness Complexity

- `agent-harness-construction` skill is missing model-tier selection guidance
- No clear guidance on when to simplify vs. expand the harness
- No skill utilization checklist for harness build/optimize tasks

## Proposed Improvements

### A. Create Missing Rule Files

Create the six missing rule files (see `rules/`) to provide authoritative guidance on behavior, engineering, skills authoring, task management, tech selection, and token efficiency.

### B. Update `harness-optimizer` Agent

- Add explicit skill references: `eval-harness`, `agent-harness-construction`, `continuous-agent-loop`
- Add model routing: Haiku for scoring and quick checks; Sonnet for orchestration and proposals

### C. Update `agent-harness-construction` Skill

- Add Model Selection section (Haiku / Sonnet / Opus tiers with use cases)
- Add Skill Utilization section (which skills to load at each workflow phase)
- Add Complexity Budget guidance (when to simplify)

## Implementation Status

- [x] Investigation complete
- [x] Create `claudedocs/ats-orchestrate-investigation.md`
- [x] Create `rules/behavioral-rules.md`
- [x] Create `rules/engineering-principles.md`
- [x] Create `rules/skill-authoring-best-practices.md`
- [x] Create `rules/task-management.md`
- [x] Create `rules/tech-stack-selection.md`
- [x] Create `rules/token-efficiency.md`
- [x] Update `agents/harness-optimizer.md`
- [x] Update `skills/agent-harness-construction/SKILL.md`
