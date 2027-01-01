# Backend agent guide

Read [the architecture](docs/architecture.md) before adding a package, port or adapter.

## Core

- No dependency on adapters, generated models, JPA, or any Spring type other than
  `@Service` and `@Transactional`.
- Every business rule is validated in the core, even if the contract checks it too.
- Finish validation before the first side effect. Return expected failures as sealed
  types; throw only for unexpected ones.
- Put `@Transactional` on the use case when several writes belong together.

## Adapters

- Generated, JPA and client models stay inside their own adapter. Map them to the domain.
- Adapters do not depend on each other, and use only their own technology: no Spring
  Data in the REST adapter, for example.
- Handle every outcome of a typed result in a `when` without an `else` branch. A new
  outcome then breaks the build until the adapter handles it.

## Tests

- Core: call an incoming port, mock the outgoing ports with Mockito. Verify the
  arguments of calls that have an effect, not every read. A small Spring core context
  is fine, but without web, data, security and the like.
- Adapter that implements a port: real infrastructure through Testcontainers, or
  WireMock for a third-party API. No mocks.
- Adapter that uses a port: real protocol, mocked port.
- Whole backend: only a few flows. Cover variations in the core.

## Ask first

- Loosening an ArchUnit rule, including the allow-list for the core.
