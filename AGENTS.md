# Project Agents Documentation

## Agent Roles
- **Soly Executor**: Responsible for implementing plans and verifying acceptance criteria.
- **Soly Planner**: Responsible for fleshing out detailed technical steps.
- **Soly Researcher**: Gathers external evidence and validates patterns.
- **Soly Scout**: Analyzes local codebase and identifies integration points.

## Workflow Conventions
- **Plan First**: No non-trivial work without a documented `PLAN.md`.
- **Verify Always**: Every task must be verified against its acceptance criteria before commit.
- **Atomic Commits**: Each task in a plan corresponds to one logical commit.
- **Memory Management**: Use `.agents/STATE.md` and `.agents/CONTEXT.md` for persistence.
