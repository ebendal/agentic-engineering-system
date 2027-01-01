# Architecture

Describes the system as it is now. Reasons belong in [decisions](decisions/README.md).

```text
browser -> frontend (UI + BFF) -> backend -> database
                 |
                 +-> third-party services that support the UI
```

- The frontend and backend are deployed independently.
- They communicate only through the API described in [contracts](../contracts/README.md).
- The browser talks to the frontend's server side (the BFF), never directly to the
  backend.
- The backend API describes the domain, not screens.
- Only the backend accesses the database.

Each app describes its own structure: [frontend](../apps/frontend/docs/architecture.md)
and [backend](../apps/backend/docs/architecture.md).

Nothing is implemented yet; these are the boundaries the apps will be built within.
