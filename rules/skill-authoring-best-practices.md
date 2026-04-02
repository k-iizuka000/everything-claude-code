# Skill Authoring Best Practices

Guidelines for creating high-quality, reusable skills.

## When to Create a Skill

Create a new skill when:

- The same multi-step workflow is repeated across sessions.
- A domain requires specialized knowledge not covered by existing skills.
- An agent or command needs sharable reference material.

Do **not** create a new skill when:

- An existing skill covers 80%+ of the use case — extend it instead.
- The guidance is project-specific and not reusable across codebases.

## File Format

Every skill lives in `skills/<name>/SKILL.md` with YAML frontmatter:

```yaml
---
name: skill-name
description: One sentence describing when to activate this skill.
origin: ECC
---
```

- `name`: lowercase with hyphens, matches directory name.
- `description`: used by agents to decide whether to load the skill; make it precise.
- `origin`: always `ECC` for first-party skills.

## Required Sections

1. **When to Activate** — Bullet list of trigger conditions.
2. **Workflow / Steps** — Numbered, actionable steps. Use imperative verbs.
3. **Anti-Patterns** — Common mistakes to avoid.

Optional sections: Examples, Benchmarking, Complementary Skills.

## Writing Style

- Use imperative voice: "Run the audit", not "The audit should be run".
- Keep each step atomic — one action per step.
- Prefer bullet lists and numbered steps over prose paragraphs.
- Code blocks for all commands and schema examples.
- Aim for 100–300 lines. If longer, split into sub-skills.

## Skill Relationships

- Reference related skills by name in a **Complementary Skills** or **See Also** section.
- Do not duplicate content from another skill — link to it instead.
- When superseding an old skill, add a compatibility note at the top for one release cycle.

## Validation Checklist

Before merging a new skill:

- [ ] Frontmatter is valid YAML with `name`, `description`, `origin`.
- [ ] `description` uniquely identifies when to use this skill.
- [ ] Workflow steps are numbered and imperative.
- [ ] Anti-patterns section exists.
- [ ] No duplication of existing skill content.
- [ ] File is under 300 lines (or justified if longer).
