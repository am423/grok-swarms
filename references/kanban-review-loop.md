# Kanban Review Loop Protocol

This document defines the approve / kick-back workflow between the Orchestrator and Executors.

## Status Flow

1. **Executor** finishes work → calls `kanban_complete` + posts summary
2. **Orchestrator** reviews the work against acceptance criteria
3. **Orchestrator** does one of:
   - Marks task **complete**
   - Issues `kanban_block` with specific correction instructions
4. **Executor** fixes issues and resubmits

## Kick-back Guidelines

When blocking a task, the orchestrator must include:

- What is wrong (be specific)
- Why it matters
- Exact steps or acceptance criteria to fix it

### Bad Example
> "This doesn't look right. Please fix it."

### Good Example
> "The order size calculation is using raw inventory instead of risk-adjusted inventory.
> Please update the formula to: `size = baseSize * kellyMultiplier * regimeMod`.
> Also add a test case for negative funding regime."

## Review Checklist (Orchestrator)

- [ ] All acceptance criteria from the original task are met
- [ ] No new bugs introduced
- [ ] Code follows project conventions
- [ ] Tests pass (if applicable)
- [ ] Edge cases considered

## Executor Responsibilities

- Always link back to the original kanban task
- Clearly state what was changed
- Flag any uncertainties or assumptions made

This loop ensures high quality while keeping the orchestrator focused on direction rather than micromanagement.
