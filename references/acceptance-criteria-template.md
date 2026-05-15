# Acceptance Criteria Template

Use this format when the orchestrator creates tasks:

**Task ID:** KAN-42  
**Title:** Implement user authentication endpoint  
**Model Choice:** grok-4.1 (simple CRUD + tests)  
**Success Criteria:**
- All unit tests pass (`pytest tests/auth* -q`)
- Endpoint returns 200 with valid JWT
- Error cases handled (invalid creds, rate limit)
- OpenAPI spec updated
- PR title follows conventional commits

**Definition of Done:**
- Code pushed to feature branch
- `kanban_complete` called
- Summary posted with test output

Load this template when the orchestrator says "create the task definition".