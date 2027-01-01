# Architecture

Describes the system as it is now. Reasons belong in [decisions](decisions/README.md).

```text
browser -> frontend -> backend -> database
```

- The frontend and backend are deployed independently.
- They communicate only through the API described in [contracts](../contracts/README.md).
- Only the backend accesses the database.

Nothing is implemented yet; these are the boundaries the apps will be built within.
