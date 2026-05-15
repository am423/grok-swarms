# grok-swarms

**Grok-powered agent swarms for Hermes Agent**

A community skill that lets a Grok 4.3 orchestrator plan with you, then dispatch swarms of specialized Grok execution agents inside isolated TMUX sessions. Full integration with Hermes native kanban for task tracking, review gates, and "approve or kick-back" loops.

## Quick Install

```bash
# Clone
git clone https://github.com/r0b0tlab/grok-swarms.git
cd grok-swarms

# Install into Hermes (recommended)
hermes skills install ./SKILL.md --name grok-swarms

# Or symlink for development
ln -s "$(pwd)/SKILL.md" ~/.hermes/skills/grok-swarms/SKILL.md
```

## Features

- Grok 4.3 orchestrator collaborates on project plans
- Dynamic model selection per sub-task (Grok variants)
- Isolated TMUX environments per execution agent
- Hermes kanban as the single source of truth for work
- Built-in review/approve/kick-back workflow
- Ready for community contribution and reuse

## Usage

Load the skill and say:

> "Start a grok-swarm for building a new feature in my repo. Work with me on the plan then spawn executors."

See [SKILL.md](SKILL.md) for the full orchestration protocol.

## Project Structure

```
grok-swarms/
├── SKILL.md
├── README.md
├── LICENSE
├── references/
│   ├── kanban-review-loop.md
│   ├── tmux-spawn-patterns.md
│   └── grok-model-config.md
└── scripts/
    └── spawn-executor.sh
```

## License

MIT — see LICENSE

## Credits

Created by @mr-r0b0t (r0b0tlab) following agentskills.io and Hermes Agent developer standards.

Contributions welcome via PRs.