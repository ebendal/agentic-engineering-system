# 0004: Typed results for expected failures

Status: accepted
Date: 2027-01-01

## Context

Adapters must translate failures such as broken validation rules. Spring projects
usually do this with exceptions and Bean Validation annotations.

## Decision

The core returns expected failures as sealed types and throws only for unexpected
ones. Validation completes before the first side effect.

## Consequences

- The compiler shows an adapter which outcomes it does not handle yet.
- Returning a failure does not roll back a transaction; throwing does. Validating
  first keeps this safe.

Rejected: **Bean Validation in the core.** Annotations only work when a validator
runs, so an invalid domain object can still exist.
