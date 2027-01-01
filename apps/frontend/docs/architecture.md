# Frontend architecture

Nothing is implemented yet; these are the boundaries the code will be built within.

## BFF

The server side of the frontend is a backend for frontend (BFF).

- Browser API calls go to `/api` on the frontend's own origin; the BFF calls the
  backend where needed.
- The BFF combines and shapes data for each screen.
- The BFF has no business rules and no database.
- Third-party services that support the UI, such as address search, are called
  from the BFF. Integrations that belong to the domain go through the backend.
- API keys stay on the server and never reach the browser.
