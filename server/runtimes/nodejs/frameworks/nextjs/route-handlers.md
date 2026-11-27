# Next.js Route Handlers

> One catch-all route mounts the `HttpApi`. Everything else in Next.js that needs application behavior calls a controller through one shared runtime.

There are no per-endpoint `route.ts` files for application capabilities, no response envelope helpers, and no `handleError`. The contract decodes, encodes, and maps errors ([Error Handling](../../../../core/error-handling.md)).

## Shared Runtime

`src/lib/shared/infra/runtime.ts` exports `runtime`, `handler`, and `dispose`, defined once in [Effect Platform](../../libraries/effect-platform/README.md#web-handler). Next.js adds two things:

- The file starts with `import "server-only"`.
- In development, hot reload can re-evaluate the module. Keep the runtime on a `globalThis` slot in development if the repository already uses that pattern for pooled clients, so reloads do not leak pools.

## API Mount

```typescript
// src/app/api/[[...path]]/route.ts
import { handler } from "@/shared/infra/runtime"

export const dynamic = "force-dynamic"

export const GET = handler
export const POST = handler
export const PUT = handler
export const PATCH = handler
export const DELETE = handler
export const OPTIONS = handler
```

- The `HttpApi` paths include the mount prefix. Set it once on the API or its groups so served paths, the generated client, and the OpenAPI document agree.
- A provider-managed mount (for example `app/api/auth/[...all]/route.ts`) is a more specific route and takes precedence. Follow [Better Auth](../../libraries/better-auth/README.md) or [Supabase Auth](../../libraries/supabase/auth.md) and keep the provider's protocol.
- Do not add Next.js response caching to this route. Application reads are cached by the client's server-state layer or by explicit Next.js cache functions ([Caching](./caching-revalidation.md)).

## Server Components

Server Components and server actions are in-process host calls ([entrypoint kinds](../../../../core/controllers.md#entrypoint-kinds)). A Server Component that needs data calls a controller through `runServer`. It does not fetch its own API over HTTP.

```typescript
// src/lib/shared/infra/run-server.ts
import "server-only"
import { Effect, Exit, type ManagedRuntime, Option } from "effect"
import { headers } from "next/headers"
import { redirect } from "next/navigation"
import { cache } from "react"
import { toAppError } from "@/common/errors/app-error"
import { runtime } from "./runtime"

export const requireActor = cache(async (): Promise<Actor> => {
  const requestHeaders = await headers()
  const actor = await runtime.runPromise(SessionVerifier.use((sessions) => sessions.verify(requestHeaders)))
  return Option.isSome(actor) ? actor.value : redirect("/sign-in")
})

export const runServer = async <A, E>(
  effect: Effect.Effect<A, E, ManagedRuntime.ManagedRuntime.Services<typeof runtime> | CurrentActor>
): Promise<A> => {
  const actor = await requireActor()
  const exit = await runtime.runPromiseExit(effect.pipe(Effect.provideService(CurrentActor, actor)))
  if (Exit.isSuccess(exit)) return exit.value
  throw toAppError(exit.cause)
}
```

```typescript
// src/app/users/[id]/page.tsx
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params
  const user = await runServer(UserController.use((controller) => controller.get({ id: UserId.make(id) })))
  return <UserProfile user={toUserView(user)} />
}
```

- `runServer` rejects with the client's `AppError` through `toAppError` ([Client Error Handling](../../../../../client/core/error-handling.md#app-error-contract-single-source-of-truth)), the same type the browser path rejects with. This file is host-edge code for the UI, so it may import the UI error type.
- `requireActor` verifies the session with the same `SessionVerifier` the `Authentication` gate uses ([Authorization](../../../../core/authorization.md)). React `cache` makes one render resolve the session once; a server action resolves it once per action. A layout or proxy check does not replace it: protect data where it is read.
- Branch on the rejected `AppError`'s `_tag` to call `notFound()` or redirect. Everything else propagates to the error boundary.
- Decoded contract values contain classes such as `DateTime`. Map to plain serializable props before passing them to a Client Component.
- A client feature's server-only prefetch module calls `runServer` ([Client API in Next.js](../../../../../client/frameworks/reactjs/metaframeworks/nextjs/api-client.md)).

## Server Actions

```typescript
"use server"

export async function createUserAction(input: CreateUserFormValues) {
  return runServer(
    UserController.use((controller) => controller.create(toCommand(input))).pipe(
      Effect.map((user) => ({ ok: true as const, id: user.id })),
      Effect.catchTags({
        EmailAlreadyRegistered: (e) => Effect.succeed({ ok: false as const, _tag: e._tag, message: e.message }),
        Forbidden: (e) => Effect.succeed({ ok: false as const, _tag: e._tag, message: e.message })
      })
    )
  )
}
```

- An action is a public entrypoint. Decode its arguments with the contract's payload schema; `runServer` resolves the actor on every call.
- Handle expected failures as typed errors inside the effect and return a plain tagged result. Thrown errors lose their type across the action boundary; reserve throwing for defects.
- Prefer the generated client and the mounted API for client-initiated mutations. Use an action when the mutation must run with a form post or must mutate cookies.
- Cookie mutation happens in the action, from a transport-neutral result the controller returns ([Transport Effects](../../../../core/controllers.md#transport-effects)).

## Rules

- `route.ts`, pages, and actions are host code. None of them is a controller.
- Host code calls exactly one controller method per operation with an explicit `CurrentActor`. Pages and actions do it through `runServer`.
- No host file imports a service, use case, repository, `SqlClient`, or a vendor SDK.
- No host file reads `process.env`; configuration is materialized in the layer graph ([Environment](./environment-variables.md)).
- Trace and log context comes from the fiber. Do not create or pass request, trace, or span identifiers.

## Checklist

- [ ] Exactly one catch-all route exports the web handler
- [ ] The runtime and the web handler share one memo map
- [ ] Provider-managed routes are mounted separately and unwrapped
- [ ] Server Components and actions call a controller through `runServer`
- [ ] Values crossing to Client Components are plain and serializable
- [ ] Actions return tagged results for expected failures
