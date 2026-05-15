# Kanban Review Loop for Grok Swarms

## Task Lifecycle

1. Orchestrator creates task with clear acceptance criteria
2. Executor claims via kanban tools
3. Executor updates status with `kanban_heartbeat` and comments
4. On finish: executor runs `kanban_complete` + posts summary
5. Orchestrator reviews:
   - If good: archive or mark done
   - If issues: `kanban_block` + detailed comment with exact fixes
6. Executor sees block, corrects, repeats from step 3

Use `/kanban show <id>` or the kanban tool to inspect at any time.