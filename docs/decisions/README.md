# Decisions

One file per significant choice, named `NNNN-short-title.md`. Keep it to one
screen: include a line only if leaving it out could lead to a different decision later.
To reverse a decision, add a new one and mark the old one as superseded.

## Index

- [0001: Kotlin, Spring Boot and PostgreSQL for the backend](0001-backend-stack.md)
- [0002: Next.js for the frontend and BFF](0002-nextjs-frontend-and-bff.md)
- [0003: OpenAPI as the contract between the apps](0003-openapi-contract.md)
- [0004: Strict hexagonal architecture in the backend](0004-hexagonal-backend.md)
- [0005: Test the backend in three layers](0005-backend-test-strategy.md)
- [0006: Typed results for expected failures](0006-typed-results.md)

## Template

```markdown
# NNNN: Title

Status: proposed | accepted | superseded by NNNN
Date: YYYY-MM-DD

## Context
What makes this choice necessary?

## Decision
What did we choose?

## Consequences
About three points: what gets easier, what gets harder.

Rejected: the alternatives, and why.
```
