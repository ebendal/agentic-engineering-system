# 0001: Tech stack

Status: accepted
Date: 2027-01-01

## Context

The blueprint needs a frontend with server-side rendering and a backend with an
API, a database, scheduled jobs and possibly events. Agents write most of the
code and a developer reviews it. The stack should therefore be quick to review,
give agents precise feedback, and have well-known conventions.

## Decision

- **Backend:** Kotlin with Spring Boot.
- **Database:** PostgreSQL.
- **Frontend:** TypeScript with React Router in framework mode.
- **Contract:** OpenAPI, from which the frontend's API client is generated.

A messaging system is left open until an example needs one.

## Consequences

Easier:

- The compilers of both languages catch many mistakes before review.
- Spring Boot covers the API, persistence, jobs and events in one codebase.
- Two languages make sharing code between the apps impractical, so the contract
  has to carry the boundary.

Harder:

- There are two toolchains to install, update and run in CI.
- Backend builds are slower and use more memory than a TypeScript backend would,
  which lengthens the agent's feedback loop.

Rejected:

- **TypeScript for both apps:** one toolchain and faster checks, but a weaker
  boundary between the apps.
- **Next.js:** a larger ecosystem, but more caching and rendering rules to get
  wrong, and it overlaps with the separate backend.
