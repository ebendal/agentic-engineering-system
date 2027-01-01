# Agentic Engineering System

A blueprint for building systems quickly with agentic engineering: developers
set direction and review, agents implement, and automated checks guard the result.

It contains example code only, with no real domain logic or business rules.

## Status

Early setup. The structure is in place and the
[tech stack](docs/decisions/0001-tech-stack.md) is chosen. There is nothing to run yet.

## Principles

- **The repo is the agent's memory.** What is not in code, docs or a check does not exist.
- **Checks over instructions.** Enforce a rule with a tool where possible; write it down otherwise.
- **Explicit boundaries.** The apps share an API contract, never code.
- **Small steps.** One concern per pull request, so that review stays fast.

## Structure

| Path | Purpose |
| --- | --- |
| [`apps/frontend`](apps/frontend/README.md) | UI and backend for frontend (BFF) |
| [`apps/backend`](apps/backend/README.md) | API, database, scheduled jobs, events |
| [`contracts`](contracts/README.md) | API schema shared by both apps |
| [`docs/architecture.md`](docs/architecture.md) | The system as it is now |
| [`docs/decisions`](docs/decisions/README.md) | Why we made significant choices |
| [`AGENTS.md`](AGENTS.md) | Instructions for coding agents |

## Roadmap

1. Repository structure and agent instructions
2. Tech stack
3. Two minimal apps and a single check command
4. CI and deployment
5. Feature workflow from GitHub issue to reviewed pull request
