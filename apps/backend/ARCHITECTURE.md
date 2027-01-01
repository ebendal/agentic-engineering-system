# Backend architecture

A strict hexagonal architecture. The reasons are in decisions
[0004](../../docs/decisions/0004-hexagonal-backend.md),
[0005](../../docs/decisions/0005-backend-test-strategy.md) and
[0006](../../docs/decisions/0006-typed-results.md).

Nothing is implemented yet; this is the structure the code will follow.

## Dependencies

```text
REST adapter -> incoming port -> core -> outgoing port <- database adapter
```

Adapters know the core. The core knows only its own ports.

## Packages

```text
com.ebendal.backend
├── core
│   ├── domain           # domain objects, rules, validation
│   ├── port
│   │   ├── incoming     # use cases the core offers
│   │   └── outgoing     # what the core needs from outside
│   └── service          # implements the use cases
└── adapter
    ├── rest             # implements the OpenAPI contract
    └── database         # JPA entities and repositories, if used
```

Each adapter has its own package. Code generated from a contract belongs to the
adapter that uses it.

## Validation

| Kind | Example | Where |
| --- | --- | --- |
| Shape | Malformed JSON, missing field | Adapter, from the contract |
| Rule | Text is blank or too long | Core, returned as a typed result |

Both end up as an error response, translated by the adapter. The core does not
rely on any contract: its rules hold for every adapter that calls it.

## Transactions

The core decides what belongs together with `@Transactional`. Each adapter decides
what taking part means, and what it does on a rollback:

- Database: roll back the changes.
- Messaging: do not acknowledge the message.
- HTTP client: send a compensating call, such as cancelling the job it started.

Only the database undoes its work by itself. Other adapters must implement their
reaction, and a compensating call can fail too.
