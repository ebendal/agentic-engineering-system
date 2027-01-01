# Architecture

Describes the system as it is now. Reasons belong in [decisions](decisions/README.md).

```text
browser -> frontend (UI + BFF) -> backend -> database
                 |
                 +-> third-party services that support the UI
```

- The frontend and backend are deployed independently.
- They communicate only through the API described in [contracts](../contracts/README.md).
- Only the backend accesses the database. Its structure is described in the
  [backend architecture](../apps/backend/ARCHITECTURE.md).

## BFF

The server side of the frontend is a backend for frontend (BFF).

- The browser talks to the BFF, never directly to the backend. Its API calls go to
  `/api` on the frontend's own origin; the BFF calls the backend where needed.
- The backend API describes the domain, not screens. The BFF combines and shapes
  data for each screen.
- The BFF has no business rules and no database.
- Third-party services that support the UI, such as address search, are called
  from the BFF. Integrations that belong to the domain go through the backend.
- API keys stay on the server and never reach the browser.

Nothing is implemented yet; these are the boundaries the apps will be built within.
