# Task Management

Guidelines for decomposing, tracking, and completing tasks effectively.

## TodoWrite Usage

Use the TodoWrite tool to:

- Track progress on multi-step tasks so users can follow along in real time.
- Break ambiguous requests into concrete, ordered steps before acting.
- Surface missing information or blocked dependencies early.
- Confirm understanding of complex instructions before execution.

A good todo list reveals:

- Steps that are out of order.
- Missing prerequisite items.
- Unnecessary items that can be skipped.
- Misinterpreted requirements (visible before any code is written).

## Task Decomposition

For any task with more than two steps:

1. Write the steps out as a todo list first.
2. Identify dependencies (which steps must complete before others can start).
3. Identify which steps can run in parallel.
4. Estimate risk per step (low / medium / high).
5. Execute low-risk steps first when order is otherwise free.

## Parallel Execution

Run independent tasks in parallel using the Task tool or dmux:

- Tasks that touch different files or subsystems are usually independent.
- Review, security scanning, and testing can often run in parallel with each other.
- Never parallelize tasks that write to the same file or depend on each other's output.

## Progress Reporting

Report progress whenever:

- A meaningful unit of work is complete (not just started).
- A blocker is encountered that requires user input.
- The scope of the task changes from what was originally stated.

Keep progress reports short: what was done, what is next, any blockers.

## Definition of Done

A task is complete when:

- [ ] All checklist items are marked done.
- [ ] Changes are tested (unit + integration where applicable).
- [ ] No new linter errors or type errors are introduced.
- [ ] Documentation is updated if public interfaces changed.
- [ ] Changes are committed with a clear conventional commit message.
