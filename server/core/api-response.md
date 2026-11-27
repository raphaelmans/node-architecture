# API Response Structure

> Success bodies are the resource itself. Status codes and declared errors carry the outcome. Lists share one pagination contract.

This governs application-owned endpoints. [Provider-managed endpoints](./controllers.md#provider-managed-endpoints) keep their own protocol.

## No Success Envelope

The body is the payload, unwrapped. An envelope would add nothing: the HTTP status discriminates success from failure, the generated client returns a typed success or a typed error, and both are checked against the schema.

```json
{ "id": "550e8400-e29b-41d4-a716-446655440000", "email": "john@example.com", "name": "John Doe", "createdAt": "2026-01-15T10:30:00.000Z" }
```

| Outcome | Status | Body |
| --- | --- | --- |
| Read or update succeeded | 200 | The resource |
| Created | 201 | The resource (`HttpApiSchema.status(201)`) |
| Accepted for async processing | 202 | A handle the client can poll (`HttpApiSchema.Accepted` when empty) |
| Succeeded with nothing to return | 204 | Empty (`HttpApiSchema.NoContent`) |
| Expected failure | Declared 4xx | `{ "_tag", "message", ... }` ([Error Handling](./error-handling.md)) |
| Undecodable request | 400 | RFC 9457 problem |
| Defect | 500 | Empty |

Absence is a declared not-found error, never `null` and never `{ data: null }`.

## Lists

A list response is an object, never a bare array, so it can grow fields without breaking clients.

### Cursor Pagination (default)

Stable under concurrent inserts and the shape infinite queries expect.

```typescript
// shared/kernel/pagination.ts
import { Schema } from "effect"

export const Page = Schema.Struct({
  limit: Schema.optional(
    Schema.FiniteFromString.check(Schema.isInt(), Schema.isBetween({ minimum: 1, maximum: 100 }))
  ),
  cursor: Schema.optional(Schema.String)
})

export const Paginated = <S extends Schema.Top>(item: S) =>
  Schema.Struct({
    items: Schema.Array(item),
    nextCursor: Schema.NullOr(Schema.String)
  })
```

```json
{ "items": [{ "id": "..." }, { "id": "..." }], "nextCursor": "0198a3..." }
```

- `nextCursor` is `null` on the last page. An empty result is `{ "items": [], "nextCursor": null }`.
- The cursor is opaque to clients. Derive it from a deterministic, unique sort key (commonly the time-ordered id, or `(sortValue, id)`).
- Fetch `limit + 1` rows to learn whether another page exists; do not run a count query for it.
- Bound `limit` in the schema. The server applies the default when it is omitted.

### Offset Pagination (when a total or page jump is required)

```typescript
export const OffsetPage = Schema.Struct({
  limit: Schema.optional(Schema.FiniteFromString.check(Schema.isInt(), Schema.isBetween({ minimum: 1, maximum: 100 }))),
  offset: Schema.optional(Schema.FiniteFromString.check(Schema.isInt(), Schema.isGreaterThanOrEqualTo(0)))
})

export const OffsetPaginated = <S extends Schema.Top>(item: S) =>
  Schema.Struct({
    items: Schema.Array(item),
    total: Schema.Int,
    limit: Schema.Int,
    offset: Schema.Int,
    nextOffset: Schema.NullOr(Schema.Int)
  })
```

Use it only for admin tables and reports that show page numbers or totals. Never call a numeric offset a cursor.

### Filters, Sort, Search

Endpoint-specific filters extend the page schema in the endpoint's `query`:

```typescript
query: Schema.Struct({
  ...Page.fields,
  search: Schema.optional(Schema.String.check(Schema.isMinLength(2))),
  role: Schema.optional(Schema.Literals(["member", "admin"])),
  sort: Schema.optional(Schema.Literals(["createdAt", "name"]))
})
```

- Sort keys are a closed set of literals mapped to columns in the repository. Never interpolate a client-supplied column name.
- The repository owns the query; the service owns default and maximum limits when they are a business rule.

## Correlation

Responses do not carry a `requestId` in the body. Correlation is the W3C trace context: the HTTP server creates a span per request and continues an incoming `traceparent`. See [Observability](./observability.md) for exposing the trace id to clients and support tooling.

## Streaming and Files

Declare non-JSON responses in the contract rather than bypassing it: `HttpApiSchema.asText`, `asUint8Array`, `StreamSse`, `StreamNdjson`, and multipart payloads via `asMultipart`. The generated client understands each.

## Checklist

- [ ] Success bodies are unwrapped payloads with explicit status codes
- [ ] Lists use `Paginated(...)` or `OffsetPaginated(...)`, never a bare array
- [ ] `limit` is bounded in the schema
- [ ] Cursors are opaque and derived from a deterministic unique key
- [ ] Sort and filter inputs are closed sets, not free-form column names
- [ ] No endpoint returns `null` for absence
