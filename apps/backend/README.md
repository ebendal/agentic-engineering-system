# Backend

The API for the frontend, the database, scheduled jobs and event handling.
These share one codebase and can run as separate processes.

- [Architecture](ARCHITECTURE.md): how the code is structured
- [Agent guide](AGENTS.md): rules for coding agents
- [Decisions](../../docs/decisions/README.md): why it is built this way

## Status

Nothing to run yet. The first version will handle a single message text.

## Build

These choices apply once there is code:

- An LTS version of the JDK, and GA versions of Spring Boot.
- Maven through the wrapper, with a CI-friendly version (`${revision}`).
- One executable fat jar. Nothing is published to a Maven repository.
- All tests run during the build, so Docker is required.
