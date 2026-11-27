# AI Model, Agent, and Workflow Boundaries Convention

Load for model calls, agent or MCP tools, and durable workflow activities. Read the parent [operations](../operations.md) and [security](../security.md). Add [Effect AI](../runtimes/effect-ai.md) for model and tool mechanics and [Effect Workflow](../runtimes/effect-workflow.md) for durable execution. Both underlying modules are marked unstable; resolve signatures from the installed version.

These pieces add no layer. They are outer adapters over the same controllers every other caller uses.

## Apply

- Choose the least autonomous piece: a model gateway call inside a service for one prompt in and one validated result out; a workflow for an explicit multi-step sequence, independently retried stages, timers, or a wait for a person; an agent with tools only when the model must choose which operations to call. They compose: an activity may run a model call or a bounded agent task.
- The model gateway is not a class the application writes. It is the language-model and embedding-model service keys, implemented by a provider layer chosen at the composition root. Services may depend on those keys; modules import no provider package and no engine layer.
- The module owns what it asks: the prompt, the output schema, and the model choice. It never reads credentials or constructs a provider client.
- Model output is untrusted input. Always request structured output against a schema; a response that does not fit is a normal, recordable outcome, not a defect. A decoded value proves structure only: accuracy, authorization, provenance, and duplicate identity remain application decisions. Never accept a partial or fallback value as if it had decoded.
- The AI error type never leaves the calling service: translate the reasons the domain reacts to and let the rest become defects.
- A model call is an external effect. Never make one inside a transaction; a retry may repeat it and pay again. Budgets, settlement, and results are application records written through the owning service's atomic operations. Record reported usage and whether it was reported.
- Retry, timeout, and provider fallback are composition and service policy: bound them explicitly rather than relying on a provider default.
- Embeddings store model identifier and dimensions with each vector and compare only compatible representations.
- Agent and MCP tools are adapters: model-facing description, parameter and result schemas, and one controller call. A tool exposing an operation the API also exposes reuses that controller method and its contract schemas. The toolkit layer resolves controllers when built; a handler receives no database handle, configuration, or service lookup.
- Identity comes from the caller, never from the model. Declare the current actor as a tool dependency so the code running the model cannot compile until it provides the actor established by the authenticated transport or the run. Tool arguments, model output, and client-writable context are not identity.
- Only public errors reach the model, the same ones the endpoint declares. Everything else is a defect; provider errors and nested causes never reach the model or client.
- A write may commit before its result is delivered. A repeated call must recover the same outcome through application idempotency.
- Tool and parameter descriptions are contract; state enforced preconditions in them. Provider-defined tools perform no application operation and need no controller, but their output is untrusted evidence.
- An MCP server is a foreign-protocol route over the same toolkit: authenticate at the surrounding router, provide the actor from the verified MCP identity, and keep handlers identical. Do not assume HTTP session context secures an MCP connection.
- One schema per semantic contract, owned by its module. Only schemas crossing the client/server boundary are shared contracts; model-output and workflow schemas stay server-side. Decode at trust and serialization boundaries, not at every call.
- Activities that perform business work call one controller method, reusing the capability's controller or an internal controller method with a server-only input. An activity never queries the database or selects services. Pure sequencing, branching, timers, and suspension need no controller.
- The workflow body is replayed and must be deterministic; every effectful or non-deterministic action is inside an activity.
- Persisted scope: the payload names the organization or other access scope explicitly, and each activity rebuilds what it needs from it. It cannot depend on a live request, session, or active organization. A missing scope fails decoding; there is no default.
- Execution identity: an activity has no session. Build a machine actor acting for the recorded initiator, or for the scheduled capability that owns the run, from persisted scope (an `executionIdentity(payload)`-style helper) and provide it explicitly. It is never a replayed token or the engine's identity. Each business operation re-authorizes the initiator against current rules, so revoked access ends the run with its own outcome.
- An activity is one retry unit. Split where a failure should not repeat earlier paid or external calls; per-item model or provider work is one activity per item with bounded concurrency and a distinct name. Run cheap deterministic checks before paid calls.
- Business progress, candidates, decisions, and results live in application records. The engine owns execution position, retry bookkeeping, and recorded results. Product screens and services never read engine state.
- For tracked or resumable work, create the application run record first and derive the workflow's idempotency key from its id. The execution id authorizes nothing and does not ensure exactly-once execution. A fire-and-forget run needs no run record.
- Activities can run more than once and a workflow can be started twice. Make each operation safe to repeat and pass the activity's idempotency key to providers that accept one.
- Record an attempt failure separately from terminal run failure. Translate exhaustion, interruption, suspension, and completion into guarded transitions inside reliable operations, not only in finalizers, and reconcile stale runs after crashes.
- Review suspension: the workflow records a deferred token on the run through a controller and waits. Resuming is a protected operation: a controller authorizes the actor against the run's scope, then completes the deferred value, whether the decision comes from the UI, an agent, or an expiry job.
- Keep payloads and activity results small; large or sensitive material belongs in application records.
- Start a workflow from a business write through the outbox. Do not build a second retry queue around the engine.
- Conversation history is context, not permission or business record; persist it only for continuity, keyed by actor and scope. Retrieved documents are untrusted evidence behind a repository or provider service.
- Model calls, tool calls, and activities are spans in the request's or run's trace. Redact prompt and completion content before export and record which model and prompt version produced a stored result. Evaluations measure quality; deterministic tests still prove authorization, schema failures, idempotency, and persistence.
- A streamed response for the application's own client is declared in the contract. A chat endpoint speaking a UI library's own protocol is a foreign-protocol route that keeps its format. Either way authentication runs first, every tool call reaches a controller, and conversation state is partitioned by actor and scope.

## Verify

Before these rules bind a project, prove them on the installed versions with a small spike: one tool, one workflow with per-item activities and a suspension, and a process kill mid-run against the production engine and storage. Record guarantees the engine cannot meet.

Build toolkits, agents, and workflows with test layers; no database, provider, or network is needed to test wiring. Cover a missing actor, forged identity in arguments, a result violating its schema, error redaction, tool/endpoint parity for results and denials, a second start, a repeated activity, a mid-run failure, one failed item among many, access revoked between activities, unauthorized resume, expiry, rejected structured output, unreported usage, and provider outage.
