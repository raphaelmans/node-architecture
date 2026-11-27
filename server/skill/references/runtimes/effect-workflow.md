# Effect Workflow Convention

Load for durable multi-step work: sequences that must survive restarts, retry stage by stage, wait on a timer, or wait for a person. Read [AI boundaries](../operations/ai-boundaries.md) first, with [runtimes](../runtimes.md) and [operations](../operations.md); this leaf maps those boundaries onto Effect's workflow and cluster modules.

Both modules are marked unstable. Detect the installed version and read the bundled cluster examples and type declarations before writing code.

## Ownership

| Concern | Owner |
| --- | --- |
| Workflow definition: name, payload, result and error schemas, idempotency key | Module, server-only |
| Workflow body: order, branching, retries, timers, suspension | The workflow layer |
| Business work of a step | A controller method called from a workflow activity |
| Business progress, decisions, results | Application records |
| Execution position, recorded activity results, timers, deferred values | The engine and its storage |
| Engine, runner topology, storage, credentials | Composition root |

## Apply

- The payload carries the run id, access scope, and initiator. The workflow's idempotency key derives from the application run id, so a duplicate start attaches to the existing execution.
- The body is replayed; keep it deterministic. Every effectful or non-deterministic action belongs in an activity.
- A workflow activity is one recorded, retryable unit with a unique name per execution; include the item id for per-item activities. Its business work is one controller call with an explicit execution identity.
- Retry activities with explicit attempt bounds and a predicate; retry only failures a retry can fix. Pass the activity's stable key to providers that de-duplicate.
- Use the durable timer for waits longer than a request; never an ordinary sleep.
- Review suspension uses a durable deferred value: record its token through a controller, await it, and complete it from a protected operation.
- Compensation undoes a completed top-level step if the workflow later fails and calls a controller. It applies to top-level effects only, not nested activities.
- Payload and result schemas are encoded to storage. Treat a change as a migration: in-flight executions hold the old shape.
- Polling, resuming, and interrupting by execution id are for adapters and operator tooling, never product screens.
- An activity's result, success or declared error, is recorded; replay returns it instead of re-running the activity, so only an activity retry or an operator resume re-attempts it. Defects are captured into the execution result by default. Verify both in the adoption spike.

## Engine Selection

- The in-memory engine is for tests only. Never rely on it for suspended or long-running work.
- A single-runner cluster engine with SQL-backed storage suits one worker instance and local development against a real database.
- A multi-runner cluster with SQL storage suits several worker instances.
- Workflows execute in the deployable that provides the workflow layers and the engine, normally a worker. The HTTP server needs only a path to start and signal executions.
- Engine tables are infrastructure with their own schema or prefix and credentials, migrated in a deploy step with an owner connection where the module supports separating migration from use. Application code never reads them for business state.
- Sharding and runner configuration come from validated configuration. A topology change is an operational migration planned around in-flight executions.

## Starting, Signalling, and Recovery

- Start from the outbox dispatcher, not inside the business transaction: the use case creates the run record and enqueues the start, and the dispatcher starts the execution without waiting for its result. The execution id derives from the idempotency key, so a duplicate start attaches to the existing execution.
- Resume through a controller that authorizes the actor against the run's scope, then completes the deferred value with the token stored on the run. Cancel through a controller that makes a guarded transition and then interrupts the execution.
- Progress shown to users comes from the run record, updated by activities' controller calls.
- Decide per workflow whether an unhandled error fails the execution or suspends it for operator resume (the module provides a suspend-on-failure annotation), and state the choice in the workflow file.
- A process death skips finalizers. Run periodic reconciliation between non-terminal run records and engine state.
- Activities are at-least-once. Exactly-once external effects are not provided; combine guarded writes, provider idempotency keys, and the outbox.
- A recurring start is a scheduled entry that enqueues starts through a controller with an explicit machine actor. In a cluster use its cron support so one runner fires each tick; on serverless hosts use the platform scheduler and a protected route. Do not loop inside a workflow to implement a schedule.

## Verify

- With the in-memory engine and test controllers: a second start, a repeated activity, per-item failure isolation, access revoked between activities, timer expiry driven by the test clock, unauthorized resume, and compensation on later failure.
- Against the production engine and storage: kill the process mid-activity and confirm the execution resumes and no completed activity re-runs its controller call. Record any guarantee the engine cannot meet.
- Assert that no module outside the composition root imports the cluster module and that product code never reads engine tables or polled results for business state.

## Sources

- The installed Effect version's bundled guide, cluster examples, and workflow and cluster type declarations
- [Effect documentation](https://effect.website)
- [Effect repository](https://github.com/Effect-TS/effect)

Resolve exact definition, activity, timer, deferred, compensation, engine, and storage APIs from the installed version. Loading this leaf does not authorize introducing a workflow for work a single service call completes.
