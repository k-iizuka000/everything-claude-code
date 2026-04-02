# Tech Stack Selection

Guidelines for choosing the right technology for a task or project.

## Selection Principles

1. **Prefer boring technology.** Well-understood tools with large communities reduce risk and maintenance cost.
2. **Match the team's existing expertise.** A slightly inferior tool the team knows beats a superior tool nobody understands.
3. **Evaluate operational burden.** Every new tool has a deployment, monitoring, and upgrade cost.
4. **Require evidence.** A technology is only "better" if you can cite a concrete benchmark, case study, or firsthand experience.

## Evaluation Checklist

Before adopting a new tool or library:

- [ ] Does an existing dependency already cover this need?
- [ ] Is there an established alternative with wider adoption?
- [ ] What is the security posture? (CVE history, active maintenance, responsible disclosure policy)
- [ ] What is the license? (compatible with the project's license)
- [ ] What is the minimum viable usage? (can it be introduced incrementally?)
- [ ] What is the rollback plan if it doesn't work out?

## Model / AI Tool Routing

Use the `/model-route` command to select the right model tier:

| Tier | Model | Best For |
|------|-------|---------|
| Light | Haiku 4.5 | Deterministic checks, mechanical transforms, worker agents |
| Standard | Sonnet 4.6 | Implementation, orchestration, code review |
| Deep | Opus 4.5 | Architecture, ambiguous requirements, deep research |

Routing heuristic:
- If the task is fully defined and low-risk → **Haiku**
- If the task requires judgment or creative problem-solving → **Sonnet**
- If the task is architectural, irreversible, or highly ambiguous → **Opus**

## Library Selection

- Search npm / PyPI / crates.io / pkg.go.dev before writing utility code.
- Prefer libraries with 1000+ stars, active maintenance, and good test coverage.
- Check the GitHub advisory database for known vulnerabilities before adding any dependency.
- Pin to a specific version; review upgrade diffs before bumping.

## Anti-Patterns

- Adopting a new framework to solve a problem that a single function would fix.
- Choosing a tool because it is new, not because it is better for this use case.
- Adding a dependency without checking whether the standard library covers it.
- Skipping the security audit step for any new third-party package.
