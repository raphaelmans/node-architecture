# AI Model, Agent, and Workflow Boundaries

> Model calls, agent tools, MCP servers, and durable workflows are outer-ring adapters over the same controllers every other caller uses.

Use this when an application calls a language or embedding model, exposes operations to a model or MCP client, or runs multi-step durable work. It adds no layer. The [controller](./controllers.md), [authorization](./authorization.md), [transaction](./transaction.md), and [configuration](./configuration.md) contracts apply unchanged. On this branch the mechanisms are `effect/ai` and `effect/workflow`; both are marked unstable, so resolve exact signatures from the installed version.

## Where Each Piece Sits

| Piece | Effect form | Owns | Never owns |
| --- | --- | --- | --- |
| Model gateway | `LanguageModel` / `EmbeddingModel` services from `effect/ai`, provided by a provider layer | The model request, structured-output decoding, usage reporting, provider errors as `AiError` | Prompts' business meaning, persistence, authorization |
| Agent tool, MCP tool | `Tool` in a `Toolkit`; handlers in a toolkit layer | Model-facing description, parameter and result schemas, one controller call | Business rules, authorization, persistence, service selection |
| Agent | A service that runs `LanguageModel` with a toolkit (optionally a `Chat` session) | Instructions, the toolkit it may call, the loop | Data access outside its tools |
| Workflow | `Workflow` definition plus a layer whose body sequences `Activity`s | Activity order, retries, timers, suspension | Business rules, database access, service selection |
| Workflow activity | `Activity` | One controller call for business work, with an explicit actor | Authorization decisions, repositories |
| Composition root | Layers | Provider, model, engine, and storage selection from validated configuration | Business behavior |

Modules contain no provider package imports (`@effect/ai-*`) and no engine layers. Services may depend on the `LanguageModel` and `EmbeddingModel` service keys; they are the gateway port.

## Choose the Least Autonomous Piece

| Order | Piece | Use when |
| --- | --- | --- |
| 1 | Model gateway call inside a service | One prompt in, one validated result out: classify, extract, summarize, embed |
| 2 | Workflow | An explicit multi-step sequence, independently retried stages, timers, or a wait for a person |
| 3 | Agent with tools | The model must choose which operations to call, as in chat or open-ended requests |

Do not introduce a workflow or an agent for work a single gateway call completes. These pieces compose: a workflow activity may run a model call or a bounded agent task.

## Model Gateway

The gateway is not a class the application writes. It is the `LanguageModel` service key; a provider layer chosen at the composition root implements it.

```typescript
// modules/brief/services/company-summary.service.ts
const CompanySummary = Schema.Struct({ summary: Schema.String, industries: Schema.Array(Schema.String) })

export class CompanySummaryService extends Context.Service<CompanySummaryService, {
  summarize(notes: string): Effect.Effect<typeof CompanySummary.Type, SummaryRejected>
}>()("app/brief/CompanySummaryService") {
  static readonly layer = Layer.effect(
    CompanySummaryService,
    Effect.gen(function*() {
      const model = yield* LanguageModel.LanguageModel

      const summarize = Effect.fn("CompanySummaryService.summarize")(function*(notes: string) {
        const response = yield* model.generateObject({
          objectName: "company_summary",
          prompt: `Summarize this company for a daily brief:\n${notes}`,
          schema: CompanySummary
        }).pipe(
          Effect.catchReason(
            "AiError",
            "StructuredOutputError",
            () => Effect.fail(new SummaryRejected({ message: "The model returned an unusable summary." })),
            Effect.die
          )
        )
        return response.value
      })

      return CompanySummaryService.of({ summarize })
    })
  )
}
```

- **The module owns what it asks.** The prompt, the output `Schema`, and the choice of model belong to the service that understands them. A service that needs a specific model receives it through its layer; it never reads credentials or constructs a provider client.
- **Model output is untrusted input.** Always request structured output against a `Schema`. `generateObject` decodes the response; a response that does not fit fails with the `StructuredOutputError` reason. Treat that as a normal, recordable outcome, not a defect. A decoded value proves structure only: factual accuracy, authorization, provenance, and duplicate identity remain application decisions.
- **`AiError` never leaves the service.** Translate the reasons the domain reacts to (rejected output, content policy, quota) into domain errors and die on the rest, exactly as a repository treats `SqlError` ([Error Handling](./error-handling.md)).
- **Record usage.** The response reports token usage and may report none. Record what was reported and whether it was reported; budgets and settlement are application records owned by the calling service, not telemetry.
- **A model call is an external effect.** Never make one inside `sql.withTransaction`. A retry may repeat it and pay again. Reserve and settle budgets, and write results, through the owning service's atomic operations.
- **Embeddings** use the `EmbeddingModel` service the same way. Store the model identifier and dimensions with each vector and compare only compatible representations.
- **Tests** provide a test layer for `LanguageModel`. They never reach the network.

Retry, timeout, and provider fallback are composition and service policy: bound them explicitly rather than relying on a provider default. See [Effect AI](../runtimes/nodejs/libraries/effect-ai/README.md).

## Agent Tools Are Adapters

```text
tool handler (Toolkit layer)
  -> controller method, with CurrentActor from the invoking request or run
    -> one service or one use case
      -> repository / provider service
```

```typescript
const GetUser = Tool.make("GetUser", {
  description: "Look up one user by id. Fails when the user does not exist or the caller may not view them.",
  parameters: Schema.Struct({ id: UserId }),
  success: User.json,
  failure: UserNotFound,
  failureMode: "return"
}).addDependency(CurrentActor)

export const UserToolkit = Toolkit.make(GetUser)

export const UserToolkitLive = UserToolkit.toLayer(Effect.gen(function*() {
  const controller = yield* UserController
  return UserToolkit.of({
    GetUser: (input) => controller.get(input)
  })
}))
```

- A tool that exposes an operation the API also exposes reuses that operation's controller method and its contract schemas. Do not write a second implementation for the model to call.
- The toolkit layer resolves controllers when it is built. A handler receives nothing else: no database handle, no configuration, no service lookup.
- **Identity comes from the caller, never from the model.** Declare `CurrentActor` as a tool dependency; the code that runs the model then cannot compile until it provides the actor established by the authenticated transport or the workflow run. Tool arguments, model output, and client-writable context are not identity. Ownership, tenant, and permission rules stay in the service or use case, so they hold for every caller.
- **Only public errors reach the model.** Declare the tool's `failure` with the same public error classes the endpoint declares, and return them (`failureMode: "return"`) so the model sees `{ _tag, message }`. Everything else is a defect. Provider errors and nested causes never reach the model or the client.
- **A write may commit before its result is delivered.** If result encoding or delivery fails afterwards, a repeated call must recover the same outcome through application idempotency. A failed tool response is not evidence that nothing happened.
- **Descriptions are contract.** State the preconditions the operation enforces, such as an optimistic-concurrency version, in the tool and parameter descriptions.
- Provider-defined tools (for example hosted web search) may be added to a toolkit. They perform no application operation and need no controller, but their output is untrusted evidence.

An **MCP server** exposes the same toolkit over the MCP protocol with `McpServer` from `effect/ai`. It is a [foreign-protocol route](./controllers.md#entrypoint-kinds): authenticate at the surrounding router, provide `CurrentActor` from the verified MCP identity, and keep the handlers identical. Do not assume HTTP session context secures an MCP connection.

## Schema Ownership

Apply [schema-first contracts](./api-contracts-schema-first.md) at AI boundaries. One `Schema` per semantic contract, owned by its module, imported by every adapter.

| Boundary | Schema owner | Decoded by |
| --- | --- | --- |
| Operation invoked by HTTP, a tool, or MCP | The module's shared contracts | `HttpApi` for HTTP; the `Tool` definition for tools and MCP, using the same schemas |
| Structured model output | The module that owns the prompt | `generateObject`, before the service applies business rules |
| Workflow payload, activity result, resume value | Server-only schemas beside the workflow | The engine, on every start, replay, and resume |
| Embedding result | The gateway (`EmbeddingModel`) | The provider layer; the service checks model and dimension compatibility |
| Database write | The repository | The repository's model schema; constraints enforce integrity |

Only schemas that cross the client/server boundary belong in `shared/contracts/`. Model-output and workflow schemas stay server-side. Decode at trust and serialization boundaries, not at every method call. Never accept a partial or fallback value as if it had decoded.

## Workflows

A workflow engine sequences, retries, and suspends work. What each activity does belongs to a service or use case.

```typescript
// modules/brief/workflows/daily-brief.workflow.ts
export const DailyBrief = Workflow.make("DailyBrief", {
  payload: { runId: BriefRunId, organizationId: OrganizationId, initiatorId: UserId },
  success: Schema.Struct({ published: Schema.Boolean }),
  error: Schema.Union([BriefFailed, Forbidden]),
  idempotencyKey: ({ runId }) => runId
})

export const BriefApproval = DurableDeferred.make("DailyBrief/approval", { success: Schema.Boolean })

export const DailyBriefLive = DailyBrief.toLayer(Effect.fn(function*(payload) {
  const controller = yield* BriefController
  const asRun = Effect.provideService(CurrentActor, executionIdentity(payload))

  yield* Activity.make({
    name: "prepareContext",
    error: Schema.Union([BriefFailed, Forbidden]),
    execute: controller.prepareContext({ runId: payload.runId }).pipe(asRun)
  }).pipe(Activity.retry({ times: 3, while: (error) => error._tag === "BriefFailed" }))

  const token = yield* DurableDeferred.token(BriefApproval)
  yield* Activity.make({
    name: "markAwaitingReview",
    error: Forbidden,
    execute: controller.markAwaitingReview({ runId: payload.runId, token }).pipe(asRun)
  })
  if (!(yield* DurableDeferred.await(BriefApproval))) {
    return { published: false }
  }

  yield* Activity.make({
    name: "publish",
    error: Forbidden,
    execute: controller.publish({ runId: payload.runId }).pipe(asRun)
  })
  return { published: true }
}))
```

- **Activities call controllers.** An activity that performs business work calls one controller method. Reuse the capability's controller when the operation is the same; otherwise add an internal controller method with a server-only input. This is the stricter rule of [ADR 0009](../../docs/adr/0009-route-ai-adapters-through-controllers.md). An activity never queries the database or selects services. Pure sequencing, branching, timers, and suspension in the workflow body perform no business operation and need no controller.
- **The body must be deterministic.** On replay the engine re-runs the workflow body and returns recorded activity results. Put every effectful or non-deterministic action (model calls, reads, clock, random ids) inside an activity.
- **Persisted scope.** The payload names the organization or other access scope explicitly, and each activity rebuilds what it needs from it. An activity may run in another process, after a restart, or days later; it cannot depend on a live request, a session, or the user's active organization. A missing or malformed scope fails payload decoding. There is no default.
- **Execution identity.** An activity has no session. Build the actor from the persisted scope: a machine actor acting for the recorded initiator, or for the scheduled capability that owns a run nobody requested. Provide it with `Effect.provideService(CurrentActor, ...)`. It is never a replayed token or the engine's identity. Each business operation re-authorizes that initiator against current access rules, so revoked access ends the run with its own outcome.
- **Activity granularity.** An activity is one retry unit. Split wherever a failure should not repeat earlier paid or external calls. Per-item work that calls a model or provider is one activity per item with bounded concurrency, not a loop inside one use case. Run cheap deterministic checks before paid calls. Give repeated activities distinct names (include the item id).
- **Application run record.** Business progress, candidates, decisions, and results live in application records ([ADR 0008](../../docs/adr/0008-keep-workflow-state-in-application-records.md)). The engine owns execution position, retry bookkeeping, and recorded results; it is not the business database. Product screens and services read application records, never `Workflow.poll` output.
- **Run identity.** When a run must be found again, create the application run record first and derive the workflow's `idempotencyKey` from its id. The engine's execution id is then a deterministic function of the run id, a second start attaches to the same execution, and every caller resumes by an id it already holds. The execution id authorizes nothing. A fire-and-forget run needs no run record.
- **Idempotent activities.** An activity can run more than once and a workflow can be started twice. Make each operation safe to repeat through application state and guarded writes, and pass the activity idempotency key to providers that accept one.
- **Failure ownership.** Record an attempt failure without marking the business run terminal while retries remain. Translate exhausted failure, interruption, suspension, and completion into guarded application transitions inside reliable operations, not only in finalizers. Reconcile stale runs, because a process death can bypass every handler.
- **Review suspension.** When a run needs a person, the workflow obtains a deferred token, records it on the run through a controller, and awaits the deferred. Resuming is a protected application operation: a controller authorizes the actor against the run's scope, then completes the deferred with the decision. This holds whether the decision comes from the UI, an agent, or an expiry job.
- **Small payloads.** Workflow payloads and activity results carry identifiers and small values. Large or sensitive material belongs in application records.
- **Start through the outbox.** Starting a workflow from a business write is an external handoff: enqueue the start in the transaction and let the dispatcher call the engine ([Async Jobs + Outbox](./async-jobs-outbox.md)). Do not build a second retry queue around the engine.

Engine storage is infrastructure: its own tables and credentials, selected at composition. The in-memory engine is for tests only. See [Effect Workflow](../runtimes/nodejs/libraries/effect-workflow/README.md).

## Memory, Retrieval, and Quality

- Conversation history supplies context, not permissions or business records. Persist a `Chat` only when the feature needs continuity, and key it by the authenticated actor and scope.
- Retrieved documents and source content are untrusted evidence. Vector search sits behind a repository or provider service; services decide which sources are allowed and whether similarity is sufficient for a business decision.
- Model calls, tool calls, and activities are spans in the same trace as the request or run ([Observability](./observability.md)). Redact prompt and completion content before export, and record which model and prompt version produced a stored result.
- Evaluations measure output quality. Deterministic tests still prove authorization, schema failures, idempotency, and persistence.

## Streaming and Sessions

A streamed model or agent response is declared in the contract like any other stream (`HttpApiSchema.StreamSse` or `StreamNdjson`) when the client is the application's own. A chat endpoint that speaks a UI library's own wire protocol is a [foreign-protocol route](./controllers.md#entrypoint-kinds): keep its format. Either way authentication runs first, every tool call reaches a controller, and conversation state is partitioned by actor and scope.

## Verification

- Build toolkits, agents, and workflows with test layers. No database, provider, or network is needed to test wiring.
- Test each tool for a missing actor (must not compile or must fail), forged identity in arguments, a result that violates its schema, and error redaction.
- Test parity: the tool and the HTTP endpoint return the same result and the same denial for the same actor.
- Test workflows on the in-memory engine for a second start, a repeated activity, a failure mid-run, one failed item among many, access revoked between activities, resume by an unauthorized actor, and expiry.
- Test the gateway boundary for rejected structured output, unreported usage, and a provider outage.
- Before these rules bind a project, prove them on the installed versions with a small spike: one tool, one workflow with per-item activities and a suspension, and a process kill mid-run against the production engine and storage. Record any guarantee the engine cannot meet.

## Specializations

- [Effect AI](../runtimes/nodejs/libraries/effect-ai/README.md): provider layers, model selection and fallback, toolkits, MCP, streaming.
- [Effect Workflow](../runtimes/nodejs/libraries/effect-workflow/README.md): engine selection, storage, activities, timers, compensation.

## Checklist

- [ ] No module imports a provider package; services depend on `LanguageModel` / `EmbeddingModel`
- [ ] Every model result is decoded against a module-owned `Schema`; rejected output is a domain outcome
- [ ] `AiError` is translated or dies inside the calling service
- [ ] No model call inside a transaction; usage is recorded by the owning service
- [ ] Tool handlers call one controller method and declare `CurrentActor` as a dependency
- [ ] Tool failures are the endpoint's public errors; nothing internal reaches the model
- [ ] Workflow payload carries explicit scope and initiator; activities provide an execution identity
- [ ] Business activities call controllers; all non-determinism is inside activities
- [ ] Business state is in application records; the workflow idempotency key derives from the run id
- [ ] Resume is a protected controller operation
- [ ] Engine and storage are chosen at composition; in-memory engine only in tests
