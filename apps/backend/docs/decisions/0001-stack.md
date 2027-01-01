# 0001: Kotlin, Spring Boot and PostgreSQL for the backend

Status: accepted
Date: 2027-01-01

## Context

The backend needs an API, a database, scheduled jobs and possibly events. Agents
write most of the code, so it must be quick to review and give precise feedback.

## Decision

Kotlin with Spring Boot, and PostgreSQL.

## Consequences

- One framework covers the API, persistence, jobs and events.
- Builds are slower than with TypeScript, and the repo has two toolchains.

Rejected: **TypeScript for both apps.** One toolchain and faster checks, but it
makes sharing code between the apps tempting.
