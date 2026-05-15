# TMUX Spawn Patterns for Grok Swarms

## Basic Executor Spawn (from orchestrator)

```bash
tmux new-session -d -s grok-exec-01 -x 140 -y 45 \
  'hermes -p grok-executor chat --source swarm-executor'

# Inject initial task
tmux send-keys -t grok-exec-01 "Task ID: KAN-42
Goal: Implement user auth endpoint
Kanban board: main
Acceptance: All tests pass, PR ready
Begin work and update kanban on every major step." Enter
```

## Environment Isolation

Set these before spawning:

```bash
export HERMES_KANBAN_BOARD=main
export HERMES_KANBAN_TASK=KAN-42
export HERMES_PROFILE=grok-executor
```

## Cleanup

```bash
tmux kill-session -t grok-exec-01
```

See tmux-agent-teams skill for advanced team orchestration.