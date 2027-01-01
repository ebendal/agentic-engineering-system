# 0001: Tech stack

Status: accepted
Date: 2027-01-01

## Context

The blueprint needs a backend with an API, a database, scheduled jobs and
possibly events. The frontend has three main requirements:

- Server-side first.
- Complex user workflows can run client-side.
- A built-in backend for frontend (BFF), which keeps third-party API keys on the
  server and shields the backend API from changes in the UI.

Agents write most of the code and a developer reviews it. The stack should
therefore be quick to review, give agents precise feedback, and have well-known
conventions.

## Decision

- **Backend:** Kotlin with Spring Boot.
- **Database:** PostgreSQL.
- **Frontend and BFF:** TypeScript with Next.js, using the App Router.
- **Contract:** OpenAPI between the BFF and the backend, from which the BFF's API
  client is generated.

The boundaries of the BFF are described in [architecture](../architecture.md#bff).
A messaging system is left open until an example needs one.

## Consequences

Easier:

- The compilers of both languages catch many mistakes before review.
- Spring Boot covers the API, persistence, jobs and events in one codebase.
- Next.js renders on the server by default; client-side code is an explicit choice.
- UI changes can often be handled in the BFF without changing the contract.
- Two languages make sharing code between the apps impractical, so the contract
  has to carry the boundary.

Harder:

- There are two toolchains to install, update and run in CI.
- Backend builds are slower and use more memory than a TypeScript backend would,
  which lengthens the agent's feedback loop.
- The line between server and client code in Next.js is easy to get wrong.
- Server Actions are publicly reachable endpoints, so each one must check access
  and validate its input.
- The Next.js server cache is per instance by default. Running several instances
  needs a shared cache, or no caching of data that must be consistent.
- The BFF can grow into a second backend if its boundaries are not guarded.

Rejected:

- **TypeScript for both apps:** one toolchain and faster checks, but a weaker
  boundary between the apps.
- **React Router in framework mode:** a simpler model that can also act as a BFF,
  but server-first is less of a default and it is less widely known.
