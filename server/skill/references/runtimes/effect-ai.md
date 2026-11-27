# Effect AI Convention

Load for model calls, agent tools, agents, and MCP servers. Read [AI boundaries](../operations/ai-boundaries.md) first, with [runtimes](../runtimes.md) and [operations](../operations.md); this leaf only maps those boundaries onto Effect's AI module and its provider packages. Add [Effect Workflow](effect-workflow.md) for durable multi-step work.

Effect's AI module and provider packages are marked unstable. Detect the installed versions and read the bundled AI examples and type declarations before writing code. This leaf records ownership, not syntax.

## Ownership

| Concern | Owner |
| --- | --- |
| Provider client, credentials, HTTP client | Composition root, from the runtime configuration service |
| Which provider and model back the language and embedding model services | Composition root; a module may name a model through its layer |
| Prompt, output schema, budgets, persistence of results | The calling module's service or use case |
| Tool definitions, descriptions, parameter and result schemas | The module that owns the operation |
| Tool handlers | A toolkit layer that calls controllers |
| Agent loop and conversation state | An agent service |

Only the composition root and infrastructure layers import a provider package. Modules import the AI module's service keys and schemas only; those keys are the model gateway port.

## Apply

- Credentials are redacted values from configuration. With AI as an enabled configuration mode, a missing key fails at startup, not on the first call.
- Provide the provider's HTTP client explicitly; outbound tracing and test interception attach there.
- Keep each module's model identifiers in one place the module owns. Provider-specific options stay in the provider layer.
- A service needing a non-default model captures it in its layer. Express ordered provider fallback with explicitly bounded attempts, record which provider answered with any stored result, and remember that a retry repeats a paid call.
- Default to structured generation against a schema. Use free text only when the text itself is the product, the streaming form for streamed output, and the embedding service for vectors, persisting model identifier and dimensions with each vector.
- Every response exposes usage that a provider may leave unreported; record what was reported and whether it was.
- Model failures carry a reason union. Handle the reasons the domain reacts to inside the calling service and let the rest become defects; the AI error type never leaves the service.
- Tools: reuse contract schemas for parameters, success, and failure; describe parameters because the model reads them; declare the current actor as a tool dependency so running the toolkit requires one; return public domain errors to the model when it should continue; require approval for tools that must not run without a person's decision, backed by a protected operation.
- The loop that feeds tool results back belongs to the agent service; bound its iterations.
- An agent is a service: instructions, one toolkit, a bounded loop, and a declared error type. Conversation history can be exported and restored; persist it only when the product needs continuity, keyed by actor and scope, through a module-owned repository or the module's persisted-chat support. History is context, never a permission or business record.
- MCP is a foreign-protocol route: register the same toolkit the agent uses and mount a transport on the application's router or stdio for a local tool. The transport does not authenticate; authenticate in surrounding router middleware, provide the actor from the verified identity, restrict origins, and expose only tools meant for external agents. Use the request-scoped HTTP transport on serverless hosts, as the module documents.
- Streaming to the application's own client is declared in the API contract with a schema per event. A UI library's own stream protocol is a raw foreign-protocol route that keeps its format.
- Model and tool calls are spans in the current trace and export through the application's observability layer; redact prompt and completion content before export as the AI boundaries leaf requires.

## Verify

- Provide a test language-model layer for a valid object, a rejected object, unreported usage, and a provider outage; assert the service's domain outcomes. Tests never reach the network.
- Test toolkit handlers through the toolkit layer with test controllers and an explicit actor.
- Assert no file outside the composition root and shared infrastructure imports a provider package.
- Run the adoption spike from the AI boundaries leaf on the installed versions.

## Sources

- The installed Effect version's bundled guide and AI examples
- [Effect documentation](https://effect.website)
- [Effect repository](https://github.com/Effect-TS/effect)

Resolve exact generation, toolkit, chat, MCP, fallback, and provider-layer APIs from the installed versions. Loading this leaf does not authorize adding a provider or agent the task does not require.
