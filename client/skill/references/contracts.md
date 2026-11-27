# Contracts Slice

Use this slice for the shared contract definition, Effect `Schema` validation, form/schema composition, feature-model mapping, normalized application errors, and safe error presentation.

## Contents

- [One contract definition](#one-contract-definition)
- [Schema layers](#schema-layers)
- [Boundary decoding](#boundary-decoding)
- [AppError contract](#apperror-contract)
- [Normalization and reporting](#normalization-and-reporting)
- [Review checklist](#review-checklist)

## One Contract Definition

The server publishes one HTTP API definition built from Effect `Schema`: records, payloads, public errors, and endpoint groups. The client does not own or copy any of it. The generated API client, form schemas, and error handling all derive from that definition.

```text
src/lib/api.ts                                   # root API definition (single-project mapping)
src/lib/shared/kernel/                           # ids, cross-module public errors, pagination, gate keys
src/lib/modules/<module>/shared/contracts/       # records, payloads, public errors, endpoint group
```

In a monorepo, import the same roles from the activated contract package's public exports. Never reach into a server application or capability package, and never import a contract from a controller, service, repository, handler, or layer module.

The contract modules are browser-safe by rule: they import only Effect core, its schema module, and the definition (not builder or server) modules of its HTTP API package. A contract that pulls in SQL, platform, service, or configuration code is a defect in the contract boundary, not something the client works around.

This rule governs application-owned APIs. Provider-native auth endpoints keep their documented protocol and supported SDK transport; do not model them in the contract definition. The integration still projects safe application-owned results and normalized errors for feature consumers.

Effect is the only schema library on the client. Do not add Zod or a second validator beside it.

## Schema Layers

| Layer | Owns |
| --- | --- |
| Shared contract | Serialized request, response, and public error shapes |
| Feature/UI schema | Form-only fields, display messages, empty-value normalization |
| Feature model | Client-shaped type, only when it differs from the decoded contract type |

Every schema has an encoded side (what crosses a boundary: wire JSON, form field strings) and a decoded type (what application code uses: branded ids, date-time values, numbers). A form's field values are the encoded side; its submit handler receives the decoded type.

Compose UI schemas from the contract's payload schema rather than recreating it: reuse its fields, then override or add only what the UI needs. The form may be stricter than the contract; it cannot be looser, because the generated client encodes the payload with the contract schema.

- UI-only fields (a confirmation email) must not reach the network. Build the payload explicitly from named fields.
- User-facing messages belong to the UI schema. Contract schemas stay message-free unless the message documents the API.
- Normalize ambiguous UI values such as `"" -> undefined` at the UI schema boundary.

- A struct-level cross-field filter runs after the fields decode, so its message appears once the individual fields are valid.
- Derive types from schemas (`Type`, `Encoded`); do not maintain parallel interfaces for the same wire shape.

Forms consume a schema through one app-owned `schemaResolver` wrapper over the installed form resolver package's Standard Schema bridge. Build each resolver once at module scope beside its schema and export it; never per render. The form schema is the form's only validator. Resolve exact schema-composition, check, filter, and resolver APIs from the installed Effect and resolver versions.

Naming: a record is `<Entity>` with its JSON variants (create/update) from the record definition; a payload that is not a record variant is `<Operation>Payload`; a public error names the domain condition (`UserNotFound`); a UI schema is `<Operation>FormSchema` with type `<Operation>Form`.

## Boundary Decoding

```text
UI input
  -> feature form schema (decode)
  -> explicit payload builder
  -> generated client encodes with the contract and sends
  -> server decodes with the same contract

network response
  -> generated client decodes success or declared error with the contract
  -> feature API maps the decoded type to a feature model when they differ
```

Feature code does not parse API responses. It passes typed values to the generated client and receives typed values back. A body that does not match the contract fails as a contract error; it never reaches feature code undecoded.

Decode explicitly only where data enters outside the API client:

| Source | Rule |
| --- | --- |
| URL search and route params | Decode with a schema whose encoded side is strings; fall back to a safe default rather than throwing during render |
| Browser storage | Parse, then decode; treat failure as "no stored value" |
| Cross-context messages, realtime payloads | Decode before use; ignore values that do not decode |
| Third-party SDK results | Decode the fields the application depends on at the adapter boundary |

Use a non-throwing decode where failure is an expected branch, and a throwing decode only where failure is a programming error.

Values that cross a serialization boundary (hydration, storage, messaging) and query keys must be plain data. Map decoded Effect values such as date-times, options, redacted secrets, and class instances to plain feature models first, in a pure helper that server prefetch can reuse.

## AppError Contract

UI code branches only on `AppError`, never on Effect, HTTP client, SDK, or provider error types.

`AppError` is one class carrying:

- `_tag`: the branching key. For a declared error it is the server's stable tag (for example a module's not-found or conflict tag). Client-generated tags cover network failure, invalid request, contract violation, and unexpected failure.
- `kind`: a coarse classification: `declared`, `invalid_request`, `network`, `contract`, `unexpected`.
- `message`: display-safe text. Only declared errors carry the server's message; every other kind uses fixed client text.
- `status` when known, and `cause` holding the original value. For a declared error the cause is the decoded contract error instance, so a caller that needs a typed field (a retry hint, a conflicting value) narrows on it.

What each failure becomes:

| Situation | `kind` |
| --- | --- |
| The server returned an error the endpoint or its gates declare | `declared` |
| The server rejected an undecodable request | `invalid_request` |
| The request never completed (offline, DNS, CORS, timeout) | `network` |
| A body failed to decode, or a request value could not be encoded | `contract` |
| A server defect, an undeclared status, or a client bug inside the call | `unexpected` |

There is no `code`, no `requestId`, and no `fieldErrors` member. The tag replaces the code; error bodies carry no request id (correlation is trace context); field messages come from the form schema.

Branch on a specific `_tag` when the product reacts to that condition, and fall back on `kind` otherwise. Never string-match messages or branch on status codes. Typical handling: `Unauthorized` starts the session-expired flow owned by the auth feature; `Forbidden` shows a permission message without retry; not-found tags render a not-found state; conflict or business-rule tags show an inline message near the action or field; `RateLimited` backs off using its declared retry hint; `network` shows an offline message; `invalid_request`, `contract`, and `unexpected` show a generic message, with the error boundary for queries that cannot render.

## Normalization and Reporting

Normalization happens once per path, by the runner that forms the Promise boundary: the API runner (`RunApi`) in the browser and the server runner (`runServer`) for in-process calls. Both apply the same `toAppError`, so both paths reject with one type:

```text
effect failure -> classify whole cause -> AppError -> rejected Promise -> server-state cache error -> UI
                          |
                          +-> one operational record, unless kind is "declared"
```

- The runner inspects the complete failure cause, including defects and interruption, rather than letting the raw failure value reject the Promise.
- A cancelled request is rethrown as an abort, not converted to `AppError`.
- Feature APIs, hooks, and components never call `toAppError` and never catch-and-rewrap.
- Register `AppError` as the server-state library's default error type so every query and mutation error is typed.
- Non-API adapters (provider auth SDKs, realtime, storage) construct `AppError` directly at their own boundary with a client-owned tag.
- `AppError` instances do not cross a server-action boundary; a declared failure is returned as plain `{ ok: false, _tag, message }`.

Reporting owners:

- API runner: every non-declared failed API call, once.
- Nobody: declared errors. They are normal product outcomes.
- Framework error boundary: unhandled render/runtime failures.

Validation UX:

- Field-level messages come from the form schema before the request.
- The server's invalid-request response carries no field detail by default. Reaching it means the form schema and the contract disagree; show a generic message.
- A business rule tied to a field (duplicate email, taken slug) is a declared error; map its tag to the field in the mutation's error handler.
- If the server deliberately returns field issues, it does so as a declared error with an explicit `issues` field; read it from the error's `cause`.

Retry belongs to the query adapter: retry `network` failures within a small bound, `unexpected` only for idempotent reads if at all, never `declared`, `invalid_request`, or `contract`, and do not add a second retry layer in the client transport for the same failures.

Send non-field errors through an error/toast facade rather than importing a toast provider into feature code. Sentry remains behind the logging/error-boundary adapter.

## Review Checklist

- The client imports the contract definition from the shared boundary and redefines nothing.
- No second schema library; no manual decoding of API responses.
- UI schemas compose contract payload fields and strip UI-only fields through an explicit payload builder.
- URL, storage, and message input is decoded with a safe fallback.
- Cached, hydrated, or stored values and query keys are plain data.
- UI branches on `AppError._tag` or `kind` and never sees Effect or provider errors.
- Only declared errors display a server-provided message.
- Normalization and reporting of failed API calls happen once per path, in the runner; declared errors are not reported.

## Official Implementation References

- [Effect documentation](https://effect.website/docs)
- [Standard Schema](https://standardschema.dev/)
- [React Hook Form resolvers](https://github.com/react-hook-form/resolvers#readme)

Effect `Schema` is the contract substrate on this branch because one definition yields server decoding, the typed client, and declared errors. Resolve exact Effect APIs from the installed version: the package's bundled `AGENTS.md` and type declarations take precedence over memory, examples, or older guides. Several Effect modules used here are marked unstable and may change in a minor release.

## Derivation Sources

Derived from the source repository's validation-schema, error-handling, domain-logic, client-api-architecture, React error-handling, React environment, and React forms documents, plus the monorepo package-boundaries document. These paths are provenance only in an installed skill.
