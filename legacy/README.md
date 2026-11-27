# Legacy Reference

This folder contains historical documentation that is useful for context but is not canonical. It describes the stack that preceded `main`, and therefore also precedes the Effect-native guidance on this branch; none of its mechanisms apply here.

Use the canonical docs first:

- [client/README.md](../client/README.md)
- [server/README.md](../server/README.md)

Use the legacy material only when you need prior examples or historical rationale:

- [Legacy Client Overview](./client/overview.md)
- [Legacy Server Overview](./server/overview.md)

Rules:

- Do not treat `legacy/*` as source of truth.
- Do not copy patterns from legacy docs into canonical docs without re-validating them.
- Prefer adding changelog entries in `change-logs/` when canonical guidance evolves away from legacy material.
