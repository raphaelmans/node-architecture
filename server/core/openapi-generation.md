# OpenAPI Generation

> The OpenAPI document is a rendering of the `HttpApi` definition. There is no generator step to configure and no second schema to keep in sync.

## Rules

- The `HttpApi` definition is canonical ([Schema-First Contracts](./api-contracts-schema-first.md)). Never hand-write or hand-edit an OpenAPI schema for an application endpoint.
- Paths, methods, parameters, bodies, status codes, declared errors, and security schemes come from the definition.
- Add documentation metadata with annotations on the API, group, endpoint, or schema. Do not post-process the document to add what an annotation can express.

## Serving

```typescript
import { HttpApiBuilder, HttpApiScalar } from "effect/http-api"

const ApiLive = HttpApiBuilder.layer(Api, { openapiPath: "/openapi.json" })
const DocsLive = HttpApiScalar.layer(Api, { path: "/docs" })
```

`HttpApiSwagger` is available if Swagger UI is preferred. Decide per deployable whether `/docs` and `/openapi.json` are public; an internal API should serve them only outside production or behind authentication.

## Annotating

```typescript
export class UsersApi extends HttpApiGroup.make("users")
  .add(/* endpoints */)
  .annotateMerge(OpenApi.annotations({ title: "Users", description: "User management" }))
{}
```

- Give records an identifier (`Model.Class<User>("User")`, `Schema.Class`) so they render as named components instead of inline objects.
- Declared errors render as responses for their status. Middleware errors and security schemes render on every endpoint the middleware covers.
- Schema checks (`Schema.isMinLength`, numeric bounds, UUID format) render as JSON Schema constraints.

## Build-Time Artifact

A deployable with external consumers commits the document so changes are reviewable:

```typescript
// scripts/openapi.ts
import { OpenApi } from "effect/http-api"
import { writeFileSync } from "node:fs"
import { Api } from "../src/lib/api"

writeFileSync("openapi.json", JSON.stringify(OpenApi.fromApi(Api), null, 2) + "\n")
```

CI regenerates it and fails when the committed file differs. An internal API whose only client is the generated `HttpApiClient` does not need the artifact; the TypeScript compiler already checks both sides.

## Consumers

| Consumer | Uses |
| --- | --- |
| First-party TypeScript client | `HttpApiClient.make(Api)`; no OpenAPI involved |
| Third-party or non-TypeScript client | The served or committed `openapi.json`, with any SDK generator |
| API reference site | `/docs`, or the artifact in an external portal |

## Checklist

- [ ] No hand-written OpenAPI for application endpoints
- [ ] Records and payloads have identifiers
- [ ] API, groups, and non-obvious endpoints are annotated
- [ ] Exposure of `/docs` and `/openapi.json` is an explicit decision per environment
- [ ] Externally consumed APIs commit `openapi.json` and check it in CI
