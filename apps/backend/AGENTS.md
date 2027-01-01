# Backend agent guide

Read [ARCHITECTURE.md](ARCHITECTURE.md) before adding a package, port or adapter.

## Core

- No dependency on adapters, generated models, JPA, or any Spring type other than
  `@Service` and `@Transactional`.
- Every business rule is validated in the core, even if the contract checks it too.
- Finish validation before the first side effect. Return expected failures as sealed
  types; throw only for unexpected ones.
- Put `@Transactional` on the use case when several writes belong together.

## Adapters

- Generated, JPA and client models stay inside their own adapter. Map them to the domain.
- Adapters do not depend on each other.
- Translate core results exhaustively: `when` without `else`.

## Tests

- Core: call an incoming port, mock the outgoing ports with Mockito, start no Spring.
  Verify the arguments of calls that have an effect, not every read.
- Adapter that implements a port: real infrastructure through Testcontainers, or
  WireMock for a third-party API. No mocks.
- Adapter that uses a port: real protocol, mocked port.
- Whole backend: only a few flows. Cover variations in the core.

## Ask first

- Extending the ArchUnit allow-list for the core.
