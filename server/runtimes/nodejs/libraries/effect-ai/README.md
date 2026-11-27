# Effect AI Integration Convention

Use for model calls, agent tools, and MCP servers. Apply [AI boundaries](../../../../core/ai-boundaries.md) first; this page only maps them onto `effect/ai` and its provider packages.

`effect/ai` and the `@effect/ai-*` provider packages are marked unstable. Detect the installed versions and read `node_modules/effect/ai-docs` and the type declarations before writing code. This guide records ownership, not frozen syntax.

## Ownership

| Concern | Owner |
| --- | --- |
| Provider client, credentials, HTTP client | Composition root, from `ServerRuntimeConfig` |
| Which provider and model back `LanguageModel` / `EmbeddingModel` | Composition root; a module may name a model through its layer |
| Prompt, output `Schema`, budgets, persistence of results | The calling module's service or use case |
| Tool definitions, descriptions, parameter and result schemas | The module that owns the operation |
| Tool handlers | A toolkit layer that calls controllers |
| Agent loop and conversation state | An agent service using `LanguageModel` and optionally `Chat` |

Only the composition root and infrastructure layers import `@effect/ai-anthropic`, `@effect/ai-openai`, or another provider package. Modules import `effect/ai` service keys and schemas only.

## Providing the Model Gateway

```typescript
// src/lib/shared/infra/ai.ts
import { AnthropicClient, AnthropicLanguageModel } from "@effect/ai-anthropic"
import { OpenAiClient, OpenAiEmbeddingModel } from "@effect/ai-openai"
import { Effect, Layer } from "effect"
import { FetchHttpClient } from "effect/http"
import { ServerRuntimeConfig } from "./config"

const AnthropicLive = Layer.unwrap(Effect.gen(function*() {
  const config = yield* ServerRuntimeConfig
  return AnthropicClient.layer({ apiKey: config.anthropicApiKey })
})).pipe(Layer.provide(FetchHttpClient.layer))

// OpenAiLive is built the same way with OpenAiClient.layer

export const ModelGatewayLive = Layer.mergeAll(
  AnthropicLanguageModel.model("<model id>").pipe(Layer.provide(AnthropicLive)),
  OpenAiEmbeddingModel.model("<embedding model id>", { dimensions: 1536 }).pipe(Layer.provide(OpenAiLive))
)
```

- Credentials are `Redacted` values from the configuration service. A missing key fails at startup when AI is an enabled [configuration mode](../../../../core/configuration.md#configuration-modes), not on the first call.
- Keep each module's model identifiers in one place the module owns, so a model change is one reviewed edit. Provider-specific options (reasoning effort, service tier) stay in the provider layer.
- The provider needs an `HttpClient`. Provide one explicitly; that is also where outbound tracing and test interception attach.

### Per-Service Models and Fallback

A service that needs a model different from the deployable default captures it in its layer and provides it around the call. `ExecutionPlan` expresses ordered fallback with bounded attempts:

```typescript
const DraftPlan = ExecutionPlan.make(
  { provide: AnthropicLanguageModel.model("<primary>"), attempts: 2 },
  { provide: OpenAiLanguageModel.model("<fallback>"), attempts: 1 }
)

// in the service layer
const plan = yield* DraftPlan.captureRequirements
const draft = Effect.fn("Writer.draft")(function*(notes: string) { /* LanguageModel calls */ },
  Effect.withExecutionPlan(plan))
```

Fallback changes cost and output characteristics. Record which provider answered (`Model.ProviderName`) with any stored result. Bound attempts explicitly; a retry repeats a paid call.

## Call Shapes

| Need | API | Notes |
| --- | --- | --- |
| Structured result | `generateObject` with a `Schema` | Default. The value is decoded; a mismatch is the `StructuredOutputError` reason |
| Free text | `generateText` | Only when the text itself is the product |
| Streamed text | `streamText` | Returns a `Stream` of response parts; filter the text deltas |
| Embedding | `EmbeddingModel` `embed` / `embedMany` | Persist model id and dimensions with vectors |

Every response exposes usage, which a provider may leave unreported. `AiError` carries a `reason` union (rate limit, quota, content policy, network, structured output, tool errors, and others); handle the reasons the domain reacts to with `Effect.catchReason("AiError", ...)` and die on the rest inside the calling service.

## Toolkits

Toolkit rules and the example are in [AI boundaries](../../../../core/ai-boundaries.md#agent-tools-are-adapters). API notes:

- `addDependency(CurrentActor)` makes running the toolkit require an actor.
- `failureMode: "return"` lets the model see a public domain error and continue; the default ends the call.
- `setNeedsApproval` marks a tool that must not run without a person's decision. Back it with a protected operation.
- Pass the toolkit to `generateText`. The agent service owns the loop that feeds tool results back; bound its iterations.

## Agents and Chat

An agent is a service: instructions, one toolkit, a bounded loop over `LanguageModel` with that toolkit, and a declared error type. `Chat` holds conversation history and can be exported and restored through a repository the module owns or the module's persisted-chat support. When to persist it and what it may be used for: [AI boundaries](../../../../core/ai-boundaries.md#memory-retrieval-and-quality).

## MCP Server

`McpServer` exposes a toolkit, resources, and prompts over MCP. It is a foreign-protocol route ([entrypoint kinds](../../../../core/controllers.md#entrypoint-kinds)).

- Register the same toolkit the agent uses (`McpServer.toolkit(...)`), and mount an HTTP transport layer on the application's router or a stdio transport for a local tool.
- The HTTP transport does not authenticate. Authenticate in the surrounding router middleware and provide `CurrentActor` from the verified MCP identity; restrict allowed origins.
- Expose only tools whose operations are meant for external agents.
- Use the request-scoped HTTP layer on serverless hosts, as the module documents.

## Streaming and Telemetry

The streaming rule is in [AI boundaries](../../../../core/ai-boundaries.md#streaming-and-sessions): `HttpApiSchema.StreamSse` or `StreamNdjson` with a `Schema` per event for the application's own client, a raw route for a UI library's protocol. Model and tool calls are spans in the current trace and export through the application's [observability](../../../../core/observability.md) layer; redaction follows AI boundaries.

## Verification

- Provide a test `LanguageModel` layer for a valid object, a rejected object, unreported usage, and a provider outage; assert the service's domain outcomes.
- Test toolkit handlers through the toolkit layer with test controllers and an explicit actor.
- Assert no file outside the composition root and `shared/infra` imports an `@effect/ai-*` package.
- Run the [adoption spike](../../../../core/ai-boundaries.md#verification) on the installed versions.

## Sources

- Bundled guide: `node_modules/effect/AGENTS.md` and `node_modules/effect/ai-docs/src/71_ai/`
- [Effect documentation](https://effect.website)
- [Effect repository](https://github.com/Effect-TS/effect)
