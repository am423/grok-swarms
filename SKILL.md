---
name: grok-swarms
description: Use when orchestrating complex multi-agent projects. A Grok 4.3 orchestrator plans with the human then dispatches swarms of optimal Grok executors in isolated TMUX sessions using native Hermes kanban for assignment, progress, and approve/kick-back review loops.
license: MIT
metadata:
  version: "0.2.0"
  author: r0b0tlab
  tags: [multi-agent, tmux, kanban, grok, orchestration, swarms]
  related_skills: [tmux-agent-teams, hermes-agent, writing-plans, kanban-orchestrator]
---

# Grok Swarms

Grok Swarms turns Hermes into a high-scale orchestrator for Grok-powered agent teams. A single Grok 4.3 instance acts as the human-facing planner and reviewer. It dispatches focused Grok executors (choosing the best model variant per task) inside dedicated tmux windows, each with its own kanban task, isolated workspace, and strict review gate.

Load this skill only when Clay explicitly asks for a Grok swarm, Grok executors, Hermes Kanban multi-agent orchestration, or a tmux-backed Grok review loop.

## Current Status

This is an experimental lane, not the default route for research or coding.

- Codex remains the controller and final verifier.
- AgenticNetwork Grok canary must be fresh before dispatching Grok executors.
- Hermes `x_search` remains the default SuperGrok research lane.
- Standalone `grok --no-auto-update -p` remains the preferred single-run Grok lane.
- Social/account actions are out of scope for swarms.

Before any live executor dispatch:

```bash
npm run router:health
npm run router:readiness
npm run router:refresh-canaries -- --runner grok
npm run canary:controller-once-grok
```

Do not treat a passing smoke test as approval for worker fanout. A swarm still needs explicit scope, worker count, worktree isolation, allowed tools, stop rules, and review cadence.

## When to Use

Use for:

- broad projects with independent tasks that benefit from parallel Grok reviewers or executors;
- research/build splits where one orchestrator can review several bounded outputs;
- Hermes Kanban experiments where durable task state is more useful than a single chat transcript;
- cases where AgenticNetwork confirms Grok is eligible and the work can stay read-only or isolated.

Do not use for:

- ordinary one-shot coding, review, or research tasks;
- secret-adjacent, wallet, social-write, production, or reputation-sensitive work;
- dirty shared checkouts;
- tasks that lack acceptance criteria or a clear owner review step.

## Core Workflow

1. Plan with Clay and write acceptance criteria.
2. Create or select a Hermes Kanban board.
3. Refresh runner eligibility and verify Grok canary freshness.
4. Create isolated worktrees or read-only task packets.
5. Have Clay start real tmux sessions on the Mac when persistent executor terminals are needed.
6. Assign one task per executor with `HERMES_KANBAN_TASK` and `HERMES_KANBAN_BOARD`.
7. Orchestrator reviews executor output against acceptance criteria.
8. Either approve, partially accept, or kick back with exact correction instructions.
9. Clean up sessions and report Lumi state.

## Running Executor Sessions on the User's Machine

When dispatching Grok executors, always have the user run the tmux commands in their actual terminal, not inside the Hermes chat interface.

The terminal tool available in chat is a sandboxed environment and does not have persistent tmux sessions or the same tool access as the user's real machine.

### Recommended Workflow

1. Orchestrator provides the exact commands to the user.
2. User runs `tmux new-session` in their real terminal.
3. User attaches to the session and exports `HERMES_KANBAN_TASK` and `HERMES_KANBAN_BOARD`.
4. Orchestrator provides the initial task prompt to paste inside the tmux session.

### Pitfalls

- Trying to create or attach to tmux sessions through the chat interface's terminal tool.
- Assuming sessions created in the chat environment will be visible or persistent on the user's Mac.
- Forgetting to set the kanban environment variables inside the tmux session before starting work.

## References

- `references/kanban-review-loop.md` for approve/kick-back protocol.
- `references/tmux-spawn-patterns.md` for tmux setup and environment isolation.
- `references/grok-model-config.md` for orchestrator/executor model profile guidance.
- `references/acceptance-criteria-template.md` for task definitions.

## Verification Checklist

- [ ] Grok canary is fresh and accepted.
- [ ] Controller-once Grok canary passes for bounded no-web dispatch.
- [ ] Board scope, worker count, retry cap, stop rules, and reporting cadence are explicit.
- [ ] Every executor has an isolated workspace or read-only input packet.
- [ ] No secrets, credentials, social writes, wallet actions, provider mutations, or live deployments are in scope.
- [ ] Orchestrator independently reviews outputs and reruns relevant verification.
- [ ] tmux sessions and temporary worktrees are cleaned up or intentionally preserved with paths.
- [ ] Lumi status reports local, committed, pushed, and deployed/live.
