# 0005: Test the backend in three layers

Status: accepted
Date: 2027-01-01

## Context

Tests must cover functional flows, run fast enough for an agent's feedback loop,
and prove that the real infrastructure works.

## Decision

- **Core:** tested through the incoming ports with mocked outgoing ports. Unit
  tests per class only for what cannot be reached that way.
- **Adapters:** each tested end to end on its own, against real infrastructure.
- **Whole backend:** a minimal set with the full Spring context and real
  infrastructure, used as in production.

All three run during the build, with Testcontainers where infrastructure is needed.

## Consequences

- Most functional flows are covered by tests that need no infrastructure.
- Refactoring inside the core rarely breaks tests.
- The build needs Docker.

Rejected: **In-memory fakes or H2 in core tests.** The arguments passed to a port
are often the result to verify, and a fake hides them.
