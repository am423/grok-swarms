# Grok Model Configuration for Swarms

This file defines recommended model profiles for orchestrator and executor roles.

## Recommended Setup

### Orchestrator Profile (Human-facing)
- **Model**: `grok-4.3` (or latest reasoning model)
- **Purpose**: Planning, task decomposition, review, and kick-back decisions
- **Strengths**: Complex reasoning, long context, high-quality planning

### Executor Profiles

| Profile Name     | Model     | Use Case                          | Speed | Cost | Reasoning |
|------------------|-----------|-----------------------------------|-------|------|-----------|
| `grok-exec-fast` | grok-4.1  | Simple implementation tasks       | High  | Low  | Medium    |
| `grok-exec-mid`  | grok-4.2  | Standard feature work             | Medium| Medium| Good      |
| `grok-exec-deep` | grok-4.3  | Complex logic, architecture, bugs | Low   | High | Excellent |

## Profile YAML Example

```yaml
orchestrator:
  name: grok-orchestrator
  model: grok-4.3
  system_prompt: |
    You are a senior engineering lead. Break work into clear tasks,
    review executor output against acceptance criteria, and give
    precise kick-back instructions when needed.

executor-fast:
  name: grok-exec-fast
  model: grok-4.1
  system_prompt: |
    You are a fast, reliable implementation agent. Focus on clean,
    correct code. Report progress via kanban.

executor-deep:
  name: grok-exec-deep
  model: grok-4.3
  system_prompt: |
    You are a senior engineer handling complex tasks. Think carefully
    and produce high-quality solutions.
```

## Usage

When dispatching executors, the orchestrator should choose the profile based on task complexity:

- Simple / mechanical tasks → `grok-exec-fast`
- Standard features → `grok-exec-mid`
- Architecture, hard bugs, research → `grok-exec-deep`
