# Agent guide

Blueprint for systems built with agentic engineering.
Example code only: never add real domain logic or business rules.

## Layout

- `apps/frontend`: UI and BFF. No database access, no business rules. The browser never calls the backend directly.
- `apps/backend`: API, persistence, scheduled jobs, events. Read `apps/backend/AGENTS.md` before working here.
- `contracts`: API schema, the only thing the apps share. It describes the domain, not screens. Change it first, then both apps.
- `docs`: what concerns both apps. Each app has its own `docs` for the rest.
  - `architecture.md`: the structure as it is now. Update it when the structure changes.
  - `decisions`: why things are the way they are. Read the relevant ones before changing a design.

## Working agreement

- Work on a branch, one concern per PR.
- Never merge a PR or push to `main`; a human reviews and merges.
- Behaviour changes need a test.
- Report what you did not do or could not verify.
- Record significant choices in the `docs/decisions` of the app, or of the root if both apps are affected.

## Ask first

- New dependencies.
- Destructive database migrations.
- CI or deployment changes.
