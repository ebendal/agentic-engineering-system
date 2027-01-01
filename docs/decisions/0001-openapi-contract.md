# 0001: OpenAPI as the contract between the apps

Status: accepted
Date: 2027-01-01

## Context

The BFF and backend use different languages and are deployed independently.

## Decision

An OpenAPI schema in `contracts` describes the backend API. The BFF's client is
generated from it.

## Consequences

- A contract change shows up as a compile error in the BFF.
- Code generation becomes part of the build.
