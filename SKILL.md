---
name: grok-swarms
description: Use when you need to orchestrate complex multi-agent projects. Deploys a Grok 4.3 orchestrator that collaborates with the human to build a plan, then spawns swarms of Grok 4.1 execution agents in isolated TMUX sessions. Leverages Hermes native kanban for task assignment, progress tracking, and review loops where the orchestrator approves or kicks back work with correction instructions.
license: MIT
metadata:
  version: "0.1.0"
  author: r0b0tlab
  tags: [multi-agent, tmux, kanban, grok, orchestration, swarms]
  related_skills: [tmux-agent-teams, hermes-agent, writing-plans, kanban-orchestrator]
---

# Grok Swarms

Grok Swarms turns Hermes into a high-scale orchestrator for Grok-powered agent teams. A single Grok 4.3 instance acts as the human-facing planner and reviewer. It dispatches focused Grok 4.1 executors inside dedicated tmux windows, each with its own kanban task, isolated workspace, and strict review gate before work is accepted.

## When to Use
- Large feature implementations, research projects, or refactorings that benefit from parallel specialized agents
- You want Grok 4.3 quality planning + review while keeping execution cheap/fast with Grok 4.1
- You already use Hermes kanban and tmux-agent-teams patterns and want a Grok-specific variant
- Projects where you need explicit "approve or kick-back with instructions" loops

Do not use for simple one-off tasks or when you prefer a single agent.

## Core Workflow

1. **Plan Phase (Orchestrator + Human)**
   - Orchestrator loads `writing-plans` or `kanban-orchestrator` patterns
   - Collaborates with you to produce a numbered task list with clear success criteria
   - Creates kanban board entries via the `kanban` tool (or `/kanban create`)

2. **Dispatch Phase**
   - For each task, the orchestrator runs:
     ```bash
     tmux new-session -d -s grok-exec-N -x 120 -y 40 \
       'hermes -p grok-executor chat'
     ```
   - Sends the specific task + kanban task ID + acceptance criteria into the new session
   - Sets `HERMES_KANBAN_TASK` and `HERMES_KANBAN_BOARD` env so the executor only sees its work

3. **Execution (Grok 4.1 Agents)**
   - The orchestrator chooses the optimal Grok model variant (4.1, 4.3, etc.) for each sub-task based on complexity, cost, and speed needs
   - Each executor works autonomously inside its tmux pane
   - Uses kanban tools (`kanban_comment`, `kanban_heartbeat`, `kanban_block`) to report status
   - On completion calls `kanban_complete` and sends a summary back to the orchestrator channel or via a shared note

4. **Review Loop (Orchestrator)**
   - Orchestrator polls kanban or receives notifications
   - Reviews output against acceptance criteria
   - Either:
     - `kanban_complete` + archive the task, or
     - `kanban_block` with clear "kick back" comment containing exact fixes required
   - Executor picks up the block, corrects, and resubmits

## TMUX + Kanban Integration

Use the patterns from `tmux-agent-teams` and the built-in `kanban` toolset.

- One orchestrator tmux session (main Hermes)
- N executor tmux sessions (Grok 4.1 profiles)
- All sessions share the same kanban board (SQLite-backed, durable across restarts)
- Use `hermes kanban dispatch` or the gateway dispatcher for automatic claim/spawn if desired

## Profile Setup (Recommended)

Create dedicated profiles so model choice is clean:

```bash
hermes profile create grok-orchestrator --clone
hermes profile create grok-executor --clone
```

Then edit each profile's config.yaml:

- grok-orchestrator: model = grok-4.3 (or xai/grok-4.3), higher context
- grok-executor: model = grok-4.1 (or xai/grok-4.1), lower cost, fast

See references/profiles.md for exact config snippets.

## Scripts

The `scripts/` directory contains helper bash/python utilities for:
- batch spawning executors
- capturing tmux panes and feeding summaries to orchestrator
- kanban-to-telegram notification bridges (optional)

Load them with `source scripts/spawn-executor.sh <task-id>` inside the orchestrator session.

## References

Load these only when needed:

- `references/kanban-review-loop.md` — exact review/approve/kick-back protocol
- `references/tmux-spawn-patterns.md` — tmux commands and env var isolation
- `references/grok-model-config.md` — profile YAML examples for xAI Grok models
- `references/acceptance-criteria-template.md` — reusable task definition format

## Common Pitfalls
- Forgetting to set `HERMES_KANBAN_TASK` per executor → agents fight over the board
- Using the same profile/model for orchestrator and executors → loses the cost/quality split
- Skipping the explicit kick-back comment → executors don't know what to fix
- Not using worktree mode (`-w`) when agents edit the same repo → git conflicts
- Leaving tmux sessions running after project completion → clean up with `tmux kill-session`

## Verification Checklist
- [ ] Kanban board initialized (`hermes kanban init`)
- [ ] Orchestrator and executor profiles created with correct Grok models
- [ ] First task dispatched and visible in `hermes kanban list`
- [ ] Executor tmux session shows correct model via `/model`
- [ ] Review loop tested: block → comment with fixes → unblock → complete
- [ ] All sessions cleaned up on project end

## Quick Start Command

In your main Hermes session:

```bash
/skill grok-swarms
# then ask the orchestrator:
"Start a new grok-swarm project for <your goal>. Create the plan and spawn the first three executors."
```

The skill will guide you through the entire swarm lifecycle.