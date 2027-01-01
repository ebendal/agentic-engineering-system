# 0004: Strict hexagonal architecture in the backend

Status: accepted
Date: 2027-01-01

## Context

Business logic must stay independent of databases, protocols and generated
models, also when agents write most of the code.

## Decision

The core holds the domain, business rules and ports. Adapters depend on the core,
never the reverse. Core and adapters are packages in one Maven module.

ArchUnit enforces the rules: an allow-list for the core, no dependencies between
adapters, and only its own technology in each adapter.

Spring is allowed in the core only for `@Service` and `@Transactional`. What must
succeed or fail together is a business rule; how that happens is up to an adapter.

## Consequences

- The core can be tested without infrastructure.
- Adapters map between their own models and the domain, which costs some code.
- A violation fails a test, not the compiler.

Rejected: **Maven modules per layer.** Enforced by the compiler, but more build
structure than we want. **A Spring-free core.** Purer, but it moves transaction
boundaries out of the business logic.
