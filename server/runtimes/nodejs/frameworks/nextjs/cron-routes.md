# Cron Routes (Next.js)

> A scheduled trigger is a foreign-protocol route that runs one bounded drain through a controller.

Entrypoint duties are in [entrypoint kinds](../../../../core/controllers.md#entrypoint-kinds). What a drain claims, delivers, and retries is in [Async Jobs + Outbox](../../../../core/async-jobs-outbox.md#dispatcher). This page covers only what Next.js and the scheduler add.

## Shape

```typescript
// src/app/api/cron/dispatch-outbox/route.ts
import { runtime } from "@/shared/infra/runtime"

export const dynamic = "force-dynamic"

export async function GET(request: Request) {
  if (!(await verifySchedulerRequest(request))) {
    return new Response(null, { status: 401 })
  }
  const result = await runtime.runPromise(
    OutboxController.use((controller) => controller.drain({ limit: 100 })).pipe(
      Effect.provideService(CurrentActor, schedulerActor),
      Effect.withSpan("cron.dispatch-outbox")
    )
  )
  return Response.json(result)
}
```

- The route is a dedicated file, not an `HttpApi` endpoint. It is more specific than the catch-all mount, so it takes precedence, and it stays out of the public contract and the generated client.
- `schedulerActor` is the explicit machine actor this entrypoint constructs ([Other Callers](../../../../core/controllers.md#other-callers)). The route uses the raw runtime form, not `runServer`, because there is no user session.
- Return the drain's result directly. A total failure is a non-2xx status.

## Scheduler Authentication

- Verify the scheduler's shared secret or signature before running anything. Compare secrets in constant time.
- The secret comes from validated configuration through a small infrastructure service, never from `process.env` in the route.
- Reject unauthorized requests with `401` and an empty body.

## Platform Limits

- `dynamic = "force-dynamic"` keeps the route from being statically optimized.
- Prefer `GET` unless the scheduler sends a payload.
- Schedulers retry and overlap. Keep one invocation within the platform's execution limit and leave remaining work for the next run.
- Keep the schedule definition beside the deployment configuration.
- When the platform offers a durable scheduler or the deployable has a long-running worker, run the dispatcher there and keep the route as a trigger only.

## Checklist

- [ ] Request authenticated before any work
- [ ] Explicit machine actor, one controller call through the shared runtime
- [ ] One bounded drain per invocation, within the platform limit
- [ ] Not part of the public `HttpApi`
