# 0002: Next.js for the frontend and BFF

Status: accepted
Date: 2027-01-01

## Context

The frontend must be server-side first, allow complex workflows client-side, and
include a backend for frontend (BFF) that keeps third-party API keys on the server.

## Decision

TypeScript with Next.js, using the App Router. Its server side is the BFF, within
the [boundaries in the architecture](../architecture.md#bff).

## Consequences

- The BFF absorbs UI changes, so the backend API changes less often.
- The BFF can grow into a second backend if its boundaries are not guarded.
- The server cache is per instance by default, which matters once we scale out.

Rejected: **React Router in framework mode.** Simpler and able to act as a BFF,
but server-first is less of a default and it is less widely known.
