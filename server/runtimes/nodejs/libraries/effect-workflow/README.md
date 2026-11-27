# Effect Workflow Integration Convention

Use for durable multi-step work: sequences that must survive restarts, retry stage by stage, wait on a timer, or wait for a person. Apply [AI boundaries](../../../../core/ai-boundaries.md#workflows), [ADR 0008](../../../../../docs/adr/0008-keep-workflow-state-in-application-records.md), and [ADR 0009](../../../../../docs/adr/0009-route-ai-adapters-through-controllers.md) first. This page maps them onto `effect/workflow` and `effect/cluster`.

Both modules are marked unstable. Detect the installed version and read the type declarations and `node_modules/effect/ai-docs/src/80_cluster/` before writing code.

## Ownership

| Concern | Owner |
| --- | --- |
| Workflow definition: name, payload, result and error schemas, idempotency key | Module, server-only (`modules/<module>/workflows/`) |
| Workflow body: order, branching, retries, timers, suspension | The workflow layer |
| Business work of a step | A controller method called from a workflow activity (`Activity`) |
| Business progress, decisions, results | Application records |
| Execution position, recorded activity results, timers, deferred values | The engine and its storage |
| Engine, runner topology, storage, credentials | Composition root |

## Building Blocks

| Piece | Purpose | Rule |
| --- | --- | --- |
| `Workflow.make(name, { payload, success, error, idempotencyKey })` | Definition | Payload carries run id, scope, and initiator. `idempotencyKey` derives from the application run id |
| `Workflow#toLayer(body)` | Registers the implementation | The body is replayed; keep it deterministic |
| `Activity.make({ name, success, error, execute })` | One recorded, retryable unit | Unique name per execution; include the item id for per-item activities. `execute` calls one controller method |
| `Activity.retry(...)` | Bounded retry of an activity | Explicit `times` and `while`; retry only failures a retry can fix |
| `Activity.idempotencyKey(name)` | Stable key for the provider call an activity makes | Pass it to providers that de-duplicate |
| `DurableClock.sleep({ name, duration })` | Timer that survives restarts | Use for waits longer than a request; never `Effect.sleep` for long waits |
| `DurableDeferred` | A value supplied later from outside | Review suspension: record the token through a controller, await it, complete it from a protected operation |
| `Workflow#withCompensation` | Undo for a completed top-level step if the workflow later fails | The compensation calls a controller. It applies to top-level effects only, not nested activities |
| `Workflow#execute(payload, { discard })` | Start | With `discard: true` it returns the execution id without waiting |
| `Workflow#poll`, `#resume`, `#interrupt` | Operations by execution id | For adapters and operator tooling, not for product screens |

Schemas for payloads and results are encoded to storage, so treat a change to them as a migration: in-flight executions hold the old shape.

## Engine Selection

| Engine | Provides | Use |
| --- | --- | --- |
| `WorkflowEngine.layerMemory` | In-process execution, no persistence | Tests only |
| `ClusterWorkflowEngine.layer` over `SingleRunner.layer()` | SQL-backed message and runner storage in one process | One worker instance; local development against a real database |
| `ClusterWorkflowEngine.layer` over a multi-runner cluster layer (for Node, `NodeClusterSocket.layer` with SQL storage) | Sharded execution across runners | Several worker instances |

```typescript
// apps/worker composition root
const EngineLive = ClusterWorkflowEngine.layer.pipe(
  Layer.provide(SingleRunner.layer()),
  Layer.provide(NodeCrypto.layerDigest),
  Layer.provide(SqlLive)
)

const WorkflowsLive = DailyBriefLive.pipe(
  Layer.provide(BriefController.layer),
  Layer.provideMerge(EngineLive)
)
```

- Never rely on the in-memory engine for suspended or long-running work.
- Workflows execute in the deployable that provides the workflow layers and the engine: normally a worker, not the HTTP server. The server needs only a client path to start and signal executions.
- Engine tables are infrastructure. Give them their own schema or table prefix and credentials; run their migrations in a deploy step with an owner connection where the module supports separating migration from use. Application code never reads them for business state.
- Sharding and runner configuration come from validated configuration at the composition root.
- A runner topology change (single to multi-runner, shard count) is an operational migration. Plan it with in-flight executions in mind.

## Starting and Signalling

The rules (start through the outbox, resume through a controller, progress from the run record) are in [AI boundaries](../../../../core/ai-boundaries.md#workflows). Engine facts:

- **Start**: the dispatcher calls `execute` with `discard: true`. The execution id is derived from the idempotency key, so a duplicate start attaches to the existing execution.
- **Resume**: the controller completes the `DurableDeferred` with the token stored on the run.
- **Cancel**: the controller makes a guarded transition on the run record, then calls `interrupt` with the execution id.

## Failure and Recovery

Activities are at-least-once, idempotency keys derive from the run id, and stale runs are reconciled: see [AI boundaries](../../../../core/ai-boundaries.md#workflows). Engine facts:

- An activity's result, success or declared error, is recorded. Replay returns the recorded result instead of running the activity again, so only `Activity.retry` or an operator resume re-attempts it. Verify this on the installed version in the adoption spike.
- Decide per workflow whether an unhandled error fails the execution or suspends it for operator resume; the module provides an annotation for suspend-on-failure. State the choice in the workflow file.
- Defects are captured into the execution result by default.
- A process death skips finalizers, so finalizers cannot be the only place a run record is updated.

## Scheduling

A recurring start (a daily brief for every opted-in recipient) is a scheduled entry that enqueues starts through a controller with an explicit machine actor. In a cluster, use the cluster's cron support so one runner fires each tick; on serverless hosts use the platform scheduler and a protected route. Do not loop inside a workflow to implement a schedule.

## Verification

- With the in-memory engine and test controllers: a second start, a repeated activity, per-item failure isolation, access revoked between activities, timer expiry with `TestClock`, unauthorized resume, compensation on later failure.
- Against the production engine and storage: kill the process mid-activity and confirm the execution resumes and no completed activity re-runs its controller call.
- Assert that no module outside the composition root imports `effect/cluster`, and that product code never reads engine tables or `poll` results for business state.

## Sources

- Bundled guide: `node_modules/effect/AGENTS.md`, `node_modules/effect/ai-docs/src/80_cluster/`
- Type declarations under `node_modules/effect/dist/workflow/` and `dist/cluster/`
- [Effect documentation](https://effect.website)
- [Effect repository](https://github.com/Effect-TS/effect)
