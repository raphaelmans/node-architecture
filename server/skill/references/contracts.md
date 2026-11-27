# Contracts Slice

Use this slice for the schema-first HTTP API contract, records and payload schemas, public errors, response shapes, pagination, endpoint naming, and the derived OpenAPI document.

## Contract Ownership

One HTTP API definition, built from Effect Schema, is the contract. The server implements it, the first-party client is generated from it, and the OpenAPI document is rendered from it. Nothing about the wire is declared anywhere else: no hand-maintained client types, no second schema library, no separate OpenAPI schema.

```text
kernel                           ids, actor, cross-module errors, gate keys, pagination
module shared/contracts          records, payload schemas, public errors, the module's API group
root API definition              all groups plus API-wide middleware
```

In a monorepo, a contract crosses package boundaries through a contract package that holds the module's definition; the kernel definitions form a contract package of their own. Client code never imports a server app or capability package for wire schemas.

Contract and kernel modules are imported by the browser. They may import Effect's core, schema, and API *definition* modules and other contracts. They must not import SQL, platform, HTTP server, or handler-builder modules, nor services, layers, configuration, secrets, or UI code. Middleware is split for this reason: its key, security scheme, and error are contract; its layer is server code.

Provider-managed endpoints keep the vendor's protocol and client. Do not model them in the API definition.

## What the Schema Carries

A schema has a decoded form used by application code and an encoded form on the wire. The contract owns the conversion, so no layer writes mapping or parsing by hand.

- Identifiers are branded so different entity ids cannot be mixed up.
- Timestamps are date-time values in code and ISO strings on the wire.
- Secret payload fields are redacted values that never print.
- Server-only record fields are excluded from wire variants by declaration.
- Create and update payloads omit generated ids and managed timestamps.
- Constraints are schema checks and also appear in the OpenAPI document.
- Query and path strings are decoded to their real types.

Use a record's wire variant when the response is the record. Use an explicit schema for projections, aggregates, and payloads that are not a record. Never expose a record implicitly.

Separate shapes deliberately:

| Type | Owner | Purpose |
| --- | --- | --- |
| Wire contract | Shared contracts | Serialized data and public errors |
| Server-only command | Beside its service/use case | Internal input that differs from the wire payload |
| Client feature model, client form schema | The client feature | Client-shaped data composed from the contract |

Sharing is decided by the runtime boundary, not by how many modules use a type.

## Boundary Flow

```text
client encodes with the contract
  -> server decodes with the same schema (undecodable request is rejected)
  -> handler -> controller -> use case / service
  -> server encodes success or a declared error with the same schema
  -> generated client decodes into typed success or typed error
```

Both sides decode because they guard different trust boundaries. Neither side writes parsing code. A handler implements every endpoint of its group; a missing endpoint, wrong success type, or undeclared error must be a compile error, so use the builder form that enforces completeness.

## Responses and Pagination

There is no success envelope. The HTTP status discriminates outcomes and the generated client returns a typed success or a typed error.

- Read or update: success status with the resource. Create: created status with the resource. Accepted async work: a handle to poll. Nothing to return: no content.
- Absence is a declared not-found error, never a null body.
- A list response is an object, never a bare array, so it can grow fields.
- Default to cursor pagination: an item array and an opaque next cursor that is null on the last page. Derive the cursor from a deterministic unique sort key, fetch one extra row to detect another page, and bound the limit in the schema.
- Use offset pagination, with totals and a next offset, only for admin tables and reports that need page numbers. Never call a numeric offset a cursor.
- Filters extend the page schema. Sort keys are a closed set mapped to columns in the repository; never accept a free-form column name.
- Responses carry no correlation id in the body; correlation is the trace context (see `telemetry`).
- Declare non-JSON responses, streams, and multipart payloads in the contract rather than bypassing it.

## Error Contract

Effect separates failures by whether a caller can act on them.

| Kind | Typed | Reaches the client as |
| --- | --- | --- |
| Expected failure (public error) | Yes, declared on the endpoint | Its declared fields and status |
| Defect | No | A server error with an empty body |
| Undecodable request | Produced by the framework | A bad-request problem document; add problem-details middleware to the root API so the body is a problem document and the response is in OpenAPI and the client's error type |

There is no error class hierarchy, kind-to-status table, or central error mapper. An error is public because an endpoint declares it, and for no other reason.

- A public error is a tagged schema error with an HTTP status, defined in shared contracts. Its tag is the stable machine code clients branch on: name it for the domain condition, not the status. Renaming a tag is a breaking change.
- Every public error has a display-safe message. Add a field only when the client needs it to act. Never add causes, SQL, provider payloads, or stack text.
- Cross-module errors (unauthorized, forbidden, rate limited) live in the kernel; module errors live with the module.
- Status guidance: unauthenticated, forbidden, not found (also used to hide existence), conflict with current state, well-formed request violating a business rule, rate limited. Do not declare server-error statuses for application faults; declare an upstream-outage error only when the client is meant to react to it as product behavior.
- A non-public failure, an expected failure that never crosses the transport, stays server-side beside the service that raises it, carries no HTTP status, and must be handled or converted before the controller returns, because the controller's error type equals the contract's. When one service has many failure reasons, wrap them in one error with a reason union and handle the reasons selectively.
- Public messages are literals or built from validated domain values, never from a stringified cause.
- By layer: repositories translate known constraints and let the rest die; provider services translate the vendor failures the domain reacts to and own retry and timeout; services fail with domain errors; use cases let them propagate; controllers return exactly the contract's errors; handlers do nothing. Never swallow failures broadly in inward layers, and never convert a defect back into a public error.
- Field-level validation detail is not echoed by default. When a form needs it, return a declared error carrying an explicit, safe list of issues.
- No library error type (SQL, schema, HTTP client, AI) appears in an endpoint's error list or a controller's signature.

Reviewing the fields of public error classes is the whole audit surface for information leaks.

## Naming

An operation's identity is its group and endpoint name. That one name becomes the generated client method, the OpenAPI operation id, the handler key, and by convention the controller method, span name, and client query key. Renaming either is a contract change.

- One group per module, named as the plural resource in lower camel case, with no verbs or versions. A distinct admin or internal surface is a second group with its own middleware. A top-level group (endpoints on the client root, operation ids without the group prefix) is reserved for a small system group.
- Endpoint names are lower camel case operation verbs, not HTTP methods: list, get by key, create, update, replace, remove, current-actor forms such as `me`, or an explicit domain verb when the operation has its own rule, authorization, or side effect. Avoid vague names such as handle, process, or manage.
- Reads use the read method and never change state; commands use write methods. The client relies on this split.
- Paths are plural, lower-case, hyphenated; set the resource prefix once on the group; nest only for true ownership and at most one level; non-CRUD actions are a verb sub-path.
- Version with a prefix on the root API or a new group.

## OpenAPI

The OpenAPI document is a rendering of the API definition. Never hand-write, hand-edit, or post-process it for application endpoints; add documentation through annotations, and give records identifiers so they render as named components. Decide per environment whether the document and the reference UI are exposed; an internal API serves them only outside production or behind authentication. A deployable with external consumers commits the generated document and fails CI when it drifts; an internal API whose only client is the generated one needs no artifact.

## Evolving a Contract

Adding an optional field or endpoint is compatible. Renaming or removing a field, changing an error tag, or tightening a constraint is breaking for deployed clients: version the path or add a new endpoint and keep the old one until clients migrate. If a second transport is added, it reuses the same schemas and controller; do not introduce another schema system beside the contract.

## Review Checklist

- One definition is the only description of the wire.
- Contract and kernel modules are browser-safe.
- Records hide server-only fields by declaration; projections have explicit schemas.
- Every client-visible failure is a declared public error with a safe message and no internal fields.
- Endpoints declare every error their controller method can return, and nothing else.
- Success bodies are unwrapped with explicit statuses; lists use the pagination contract with a bounded limit.
- Names follow the group/endpoint rules and are treated as contract.
- No hand-written OpenAPI, parity suite, or duplicate schema exists.

## Official Implementation References

- [Effect documentation](https://effect.website)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457)

Effect Schema and its HTTP API modules are the executable contract. Those modules are marked unstable; resolve builders, annotations, and middleware APIs from the installed version's bundled guide and type declarations.

## Derivation Sources

Derived from the schema-first contract, API response, endpoint naming, error handling, and OpenAPI generation guides, and the monorepo package-boundary guide. Exact paths and fingerprints are maintained outside the portable skill package.
