# Schema Validation (Agnostic)

Use Effect `Schema` at **boundaries** to validate and normalize data. It is the only validation library on the client; do not add Zod or another schema system beside it.

## Rules

- Decode untrusted input at the edge: forms, URL state, storage, cross-context messages.
- API requests and responses are encoded and decoded by the generated client. Do not parse them again in feature code.
- Import public payload, response, and error schemas from the shared contract boundary. Never copy them into a feature.
- Keep UI-only composition and normalization in the client feature.
- Derive TypeScript types from schemas (`typeof S.Type`, `typeof S.Encoded`). Do not maintain parallel interfaces for the same wire contract.

## Topology Mapping

In a single-project repository containing both client and server code:

```text
src/lib/api.ts                                  root HttpApi
src/lib/shared/kernel/                          ids, errors, pagination, gate keys
src/lib/modules/<module>/shared/contracts/      records, payloads, public errors, HttpApiGroup
```

```ts
import { InviteUserPayload, User, EmailAlreadyRegistered } from "@/lib/modules/user/shared/contracts"
```

In a monorepo topology, import the same roles from the activated contract package's public exports. Do not reach into another package's files.

Do not import a contract from a controller, service, repository, handler, or layer module. The contract modules are the browser-safe set defined in [Server API Contracts: Schema-First](../../server/core/api-contracts-schema-first.md#isomorphic-rules).

## Schema Layers

| Layer | Location | Owns |
| --- | --- | --- |
| Shared wire contract | Module-local contracts in one project, or an activated contract package | Serialized request, response, and error shapes |
| Feature/UI schema | `src/features/<feature>/schemas.ts` | Form-only fields, display messages, empty-value normalization |
| Feature model | `src/features/<feature>/types.ts` | Client-shaped type, only when it differs from the decoded contract type |

## `Type` and `Encoded`

Every schema has two sides. `Encoded` is what crosses a boundary (wire JSON, form field strings). `Type` is what application code uses after decoding (branded IDs, `DateTime`, numbers). A form's field values are the schema's `Encoded` side; its submit handler receives the `Type` side.

## Composition Example

```ts
// src/features/user/schemas.ts
import { Schema } from "effect"
import { InviteUserPayload } from "@/lib/modules/user/shared/contracts"

// Contract: Schema.Struct({ email: Schema.String, name: Schema.NonEmptyString })
export const InviteUserFormSchema = Schema.Struct({
  ...InviteUserPayload.fields,
  email: Schema.String.check(
    Schema.isPattern(/^\S+@\S+$/, { message: "Enter a valid email address." })
  ),
  name: Schema.String.check(Schema.isMinLength(1, { message: "Name is required." })),
  confirmEmail: Schema.String
}).check(
  Schema.makeFilter((form) =>
    form.email === form.confirmEmail
      ? undefined
      : { path: ["confirmEmail"], issue: "Emails do not match." }
  )
)

export type InviteUserForm = typeof InviteUserFormSchema.Type

export const toInviteUserPayload = (form: InviteUserForm): typeof InviteUserPayload.Type =>
  Schema.decodeUnknownSync(InviteUserPayload)({ email: form.email, name: form.name })
```

- Spread the contract's `fields` and override or add only what the UI needs. The form can be stricter than the contract; it cannot be looser, because the generated client encodes the payload with the contract schema.
- UI-only fields (`confirmEmail`) must not reach the network. Build the payload explicitly from named fields.
- User-facing messages belong to the UI schema, passed as `message` on a check or as the `issue` of a filter. Contract schemas stay message-free unless the message is part of the API's documentation.
- A struct-level filter runs after the fields decode, so a cross-field message appears once the individual fields are valid.

## Forms

A form library consumes the form schema through its Standard Schema bridge (`Schema.toStandardSchemaV1`). The React Hook Form wrapper and the `useForm` generics are defined in [React Hook Form](../frameworks/reactjs/forms-react-hook-form.md#resolver).

- The form schema is the only validator for the form. Do not add hand-written field validation beside it.
- Build the bridge once per schema, beside the schema, not per render.

## API Data

The generated client encodes request values and decodes responses and declared errors with the contract schemas. Feature code therefore:

- passes typed values to the client and receives typed values back;
- does not call `decode*` on a response;
- never sees an undecoded body. A mismatch fails as a `contract` error ([Error Handling](./error-handling.md)).

Both sides still validate: the server guards against untrusted input, and the client guards against contract drift. Neither side writes the parsing code.

## Other Untrusted Input

Data that does not come through the API client is decoded explicitly where it enters:

```ts
// src/features/search/schemas.ts
import { Option, Schema } from "effect"

const SearchState = Schema.Struct({
  q: Schema.optional(Schema.String),
  page: Schema.optional(Schema.FiniteFromString.check(Schema.isInt(), Schema.isBetween({ minimum: 1, maximum: 500 })))
})

const decodeSearchState = Schema.decodeUnknownOption(SearchState)

export const readSearchState = (params: Record<string, string | undefined>) =>
  Option.getOrElse(decodeSearchState(params), () => ({}))
```

| Source | Rule |
| --- | --- |
| URL search params, route params | Decode with a schema whose `Encoded` side is strings; fall back to a safe default instead of throwing during render |
| `localStorage` / `sessionStorage` | Parse JSON, then decode; treat a failure as "no stored value" and discard it |
| `postMessage`, `BroadcastChannel`, realtime payloads | Decode before use; ignore messages that do not decode |
| Third-party SDK results | Decode the fields the application depends on at the adapter boundary |

Use `decodeUnknownOption` or `decodeUnknownExit` where failure is an expected branch, and `decodeUnknownSync` only where a failure is a programming error.

## Import Safety

Shared contracts may import `effect` core modules, `effect/schema`, and the definition modules of `effect/http-api`. They must not import:

- `effect/sql`, platform-node packages, or server builders;
- services, repositories, controllers, layers, loggers, or configuration;
- environment variables, secrets, filesystem, or Node-only APIs;
- React components, browser globals, stores, or query hooks.

## Naming

- Record: `<Entity>` (`Model.Class`), with `.json`, `.jsonCreate`, `.jsonUpdate` variants
- Payload that is not a record variant: `<Operation>Payload`
- Public error: the domain condition, for example `UserNotFound`
- UI schema: `<Operation>FormSchema`; its type `<Operation>Form`

Avoid separate client and server types for the same wire shape.

## Checklist

- [ ] No Zod or second schema library on the client
- [ ] Contracts imported from the shared boundary, never redefined
- [ ] Form schema composed from the contract payload's `fields`
- [ ] UI-only fields are stripped by an explicit payload builder
- [ ] No manual decoding of API responses
- [ ] URL, storage, and message input is decoded with a safe fallback

## References

- [Server API Contracts: Schema-First](../../server/core/api-contracts-schema-first.md)
- [Client API Architecture](./client-api-architecture.md)
- [Domain Logic](./domain-logic.md)
