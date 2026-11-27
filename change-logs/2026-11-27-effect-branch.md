# Effect branch

Date: 2026-11-27

The `effect` branch replaces every slice that Effect 4.x can supply with Effect-native guidance. Roles, dependency direction, tenancy, authorization, and ADRs 0001 to 0009 are unchanged in intent. [ADR 0010](../docs/adr/0010-adopt-effect-as-the-application-runtime.md) records the decision and its cost.

## Changes

### Server core

- Services, use cases, repositories, and controllers are Effect services composed with layers. Factories, the container, and paired interfaces are removed.
- Controllers are one transport-neutral service per module with one method per operation, requiring at most the current actor at call time.
- Entrypoint kinds (contract endpoint, foreign-protocol route, in-process host call, provider-managed endpoint) are defined once in the controller guide. Every kind except the last admits the caller, decodes input with a schema, provides the actor, and makes one controller call. Authentication is one core-owned gate over a `SessionVerifier` port that each identity provider implements.
- Contracts are Effect Schema inside one HTTP API definition. The server's decoding, the typed client, and the OpenAPI document derive from it; the Zod contract and separate OpenAPI generation guidance are replaced.
- Expected failures are tagged errors declared on endpoints and serialized as `{ _tag, message, ...declared fields }`. Undecodable requests return an RFC 9457 problem. Defects return an empty `500`. The `AppError` hierarchy, kind-to-status mapping, and error formatter are removed.
- Success bodies are unwrapped; the `{ data }` envelope is removed. Lists use `{ items, nextCursor }` by default, with an offset variant for tables that need totals.
- Transactions use the SQL client's fiber-local transaction scope. The transaction manager, transaction options, and transaction parameters are removed. Best-effort follow-ups use the after-commit hook; required side effects remain outbox rows.
- Configuration is declared with Effect Config and materialized once in a server runtime configuration service at the composition root.
- Logging, tracing, testing, rate limiting, identifiers, jobs and outbox, events, webhooks, and AI boundaries are restated on Effect's logger, tracer, test integration, rate limiter, workflow, and AI modules.

### Server runtimes

- Added Effect platform, Effect SQL, Effect AI, and Effect workflow guides.
- Next.js remains as a host that mounts the application's web handler. Better Auth and Supabase remain as integrations behind application-owned boundaries.

### Client

- Effect replaces the contract layer (Schema), the transport (the API client generated from the shared definition, behind the feature API), and error normalization. Feature APIs still return promises.
- React, Next.js, TanStack Query, React Hook Form, Zustand, nuqs, and shadcn are unchanged. Query keys are plain feature-owned keys.

### Portable skills

- `$server`, `$client`, `$monorepo`, and `$development` are re-derived from the rewritten sources. `$server` replaces the Drizzle, AI SDK, and Mastra leaves with Effect SQL, Effect AI, and Effect workflow leaves, and states that it targets Effect-based TypeScript servers.
- Source maps follow the renamed, deleted, and added documents; fingerprints were refreshed after review.

### Repository level

- Added ADR 0010 and cross-references from ADRs 0007, 0008, and 0009.
- Added glossary terms: Contract definition, Expected failure, Public error, Defect, and an Entrypoints and layers section (Host, Transport handler, Use case, the entrypoint kinds). Capability now refers to a transport-neutral controller; Workflow step is now Workflow activity.
- ADR 0010 records Effect atoms as a considered option that was deferred; TanStack Query stays.
- Updated `README.md`, `CONTRIBUTING.md`, monorepo package-boundary and architecture wording, development Node.js startup mapping, and consumer adoption guidance. The contract package holds the contract definition and must stay browser-safe.

## Renamed

- `server/core/api-contracts-zod-first.md` -> `server/core/api-contracts-schema-first.md`
- `server/core/zod-openapi-generation.md` -> `server/core/openapi-generation.md`
- `client/core/validation-zod.md` -> `client/core/validation-schema.md`
- `client/frameworks/reactjs/metaframeworks/nextjs/trpc.md` and `ky-fetch.md` -> `client/frameworks/reactjs/metaframeworks/nextjs/api-client.md`

## Deleted

- `server/runtimes/nodejs/libraries/trpc/`, `openapi/`, `pino/`, `drizzle/`, `ai-sdk/`, `mastra/`
- `server/runtimes/nodejs/frameworks/express/`, `hono/`, `nestjs/`
- `server/core/webhook/testing/testing-test-doubles.md`, `testing-schema-validation.md`, `testing-routing-and-business-logic.md`, `testing-contract-and-regression.md` (merged into `server/core/webhook/testing/README.md`)
- `client/frameworks/reactjs/metaframeworks/nextjs/query-keys.md`, a redirect stub (its one note moved to `api-client.md#hydration`)

Links into these paths from outside this repository break.

## Follow-ups

- The interactive guides under `assets/` are not regenerated. They still describe the `main`-branch stack.
- `docs/proposals/2026-11-14-mastra-reconciliation.md` is historical on this branch.
- Guidance that does not depend on Effect and changed here should be considered for `main`.

## Validation

- Effect examples in the foundation documents were type-checked against Effect 4.1.7, and the HTTP error bodies and status codes were observed by running a sample API.
- All four drift checks pass, the server drift-checker unit tests pass, and a repository-wide relative-link check passes outside `legacy/` and `change-logs/`.
- The official skill validator was not run.
- The durable workflow engine (replay, crash recovery) and live model calls were type-checked but not executed.
