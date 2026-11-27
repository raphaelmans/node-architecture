# Controllers

> The transport-neutral application boundary: one service per module, one method per operation, callable from every adapter.

## Purpose

```text
contract endpoint | foreign-protocol route | in-process host call | agent tool | workflow activity
                              |
                              v
                         controller
                              |
                              v
                     use case OR service
```

The contract decodes input, encodes output, assigns status codes, and serializes declared errors. The controller does none of that. It exists because a capability has several kinds of caller, and one place must decide whether this actor may run this operation.

## Entrypoint Kinds

| Kind | Examples | Admission (transport gate) |
| --- | --- | --- |
| Contract endpoint | An `HttpApi` endpoint | Gates declared as `HttpApiMiddleware` |
| Foreign-protocol route | Webhook, scheduler trigger, MCP server, UI-library stream | A raw route with its own credential check |
| In-process host call | Server Component, server action, provider hook | The host's session check, through the same `SessionVerifier` port |
| Provider-managed endpoint | A provider's native protocol routes | The provider; no controller |

Every kind except the last admits the caller, decodes input with a `Schema`, provides `CurrentActor`, and makes exactly one controller call. Leaf documents name their kind and add only what is specific to it.

- Anything that crosses a trust boundary enters application code through a controller method. That includes agent tools and workflow activities that perform business work, even for an internal operation ([AI Boundaries](./ai-boundaries.md), [ADR 0009](../../docs/adr/0009-route-ai-adapters-through-controllers.md)).
- An in-process infrastructure loop with no actor decision, such as outbox delivery, may call a service directly. It never calls a repository.
- An internal operation's controller method does not imply an HTTP endpoint.

## Provider-Managed Endpoints

An adopted provider's native protocol and enabled plugin endpoints are mounted through the provider's documented handler, beside the `HttpApi` routes, not inside them. The provider owns their wire format, cookies, redirects, and lifecycle. Do not redefine them as `HttpApiEndpoint`s or wrap them in a controller. [Better Auth](../runtimes/nodejs/libraries/better-auth/README.md) is a concrete mapping, and [ADR 0005](../../docs/adr/0005-mount-provider-managed-endpoints-natively.md) records why.

The exception covers provider-managed behavior only. Custom business operations that call the provider still go through controllers. Restrictions the application requires must also hold on directly reachable provider endpoints through supported configuration or hooks.

## Shape

```typescript
// modules/user/controllers/user.controller.ts
import { Context, Effect, Layer } from "effect"
import { CurrentActor } from "@/shared/kernel/actor"
import { Forbidden } from "@/shared/kernel/errors"
import type { UserId } from "@/shared/kernel/ids"
import { EmailAlreadyRegistered, User, UserNotFound } from "../shared/contracts"
import { UserService } from "../services/user.service"
import { RegisterUser, type RegisterUserCommand } from "../use-cases/register-user.use-case"

export class UserController extends Context.Service<UserController, {
  create(input: RegisterUserCommand): Effect.Effect<User, EmailAlreadyRegistered | Forbidden, CurrentActor>
  get(input: { readonly id: UserId }): Effect.Effect<User, UserNotFound, CurrentActor>
}>()("app/user/UserController") {
  static readonly layer = Layer.effect(
    UserController,
    Effect.gen(function*() {
      const users = yield* UserService
      const registerUser = yield* RegisterUser

      const create = Effect.fn("UserController.create")(function*(input: RegisterUserCommand) {
        const actor = yield* CurrentActor
        if (actor.kind !== "machine") {
          return yield* new Forbidden({ message: "Only provisioning clients may create users." })
        }
        return yield* registerUser.execute(input)
      })

      const get = Effect.fn("UserController.get")(function*(input: { readonly id: UserId }) {
        yield* CurrentActor
        return yield* users.getById(input.id)
      })

      return UserController.of({ create, get })
    })
  )
}
```

The transport handler is then one line per endpoint:

```typescript
// modules/user/http/user.handlers.ts
import { Effect } from "effect"
import { HttpApiBuilder } from "effect/http-api"
import { Api } from "@/api"
import { UserController } from "../controllers/user.controller"

export const UsersHandlers = HttpApiBuilder.group(
  Api,
  "users",
  Effect.fn(function*(handlers) {
    const controller = yield* UserController
    return handlers.handleAll({
      create: ({ payload }) => controller.create(payload),
      getById: ({ params }) => controller.get(params)
    })
  })
)
```

`handleAll` makes a missing endpoint, a wrong success type, or an undeclared error a compile error.

## Rules

Controller methods MUST:

- accept the contract's decoded input type (or a server-only command for an internal operation) and return the contract's decoded success type;
- declare, in their error type, exactly the errors the contract declares for that operation;
- require at most `CurrentActor` at call time; every other dependency is resolved in the layer;
- perform capability authorization for the operation, or delegate it to the service or use case that owns the rule ([Authorization](./authorization.md));
- call exactly one service method or one use case. The one permitted pre-step is authorization: resolve the target, `access.require`, then the one operation ([Authorization](./authorization.md#mapping-onto-effect)).

Controller methods MUST NOT:

- import `effect/http`, `effect/http-api`, `effect/rpc`, or a host framework;
- read headers, cookies, or configuration;
- choose status codes or build response bodies;
- call a repository, `SqlClient`, or a vendor SDK;
- orchestrate several services (write a use case);
- open a transaction.

One controller service per module is the default. Split it when operations stop sharing dependencies or ownership.

## Mapping

Mapping is declarative:

| Concern | Where it lives |
| --- | --- |
| `Date` ↔ ISO string, branded IDs, redacted secrets | The contract schema's encoding |
| Hiding server-only fields | `Model.FieldOnly` on the record |
| Absence → not-found error | The service (`Option` → `UserNotFound`) or the controller when absence is capability-specific |
| Response drift guard | The handler encodes through the success schema; a value that does not fit fails as a defect |

Write an explicit mapping function only when the response is a projection the record's `json` variant cannot express. Keep it beside the controller.

## Transport Effects

When an operation needs a transport effect such as setting a cookie, the controller returns a transport-neutral result (for example `{ user, session: { token } }`) and the handler performs the header or cookie mutation. The controller never imports the response API.

## Other Callers

| Caller | How it supplies `CurrentActor` |
| --- | --- |
| Contract endpoint | Authentication middleware declared on the group ([Authorization](./authorization.md#mapping-onto-effect)) |
| Foreign-protocol route | The route, after its credential check: an explicit machine actor (webhook, scheduler trigger) or the verified caller (MCP, UI stream) |
| In-process host call | The actor `SessionVerifier` returns for the host's request headers |
| Workflow activity | `Effect.provideService(CurrentActor, executionIdentity(payload))`, built from persisted scope |
| Agent tool | The actor of the request or run that invoked the agent |

No caller reuses a browser session token or invents a full-access system user.

## Testing

Test a controller by providing its layer with test layers for the service and use case it calls, and an explicit `CurrentActor`. No HTTP types appear. See [Server Layer Testing](./testing-service-layer.md).

## Checklist

- [ ] Handler calls one controller method and nothing else
- [ ] Controller imports no transport or host-framework module
- [ ] Method error type equals the endpoint's declared errors
- [ ] Method requires at most `CurrentActor`
- [ ] Exactly one downstream service or use-case call, after at most the authorization pre-step
- [ ] Authorization for the operation is enforced before the downstream call or inside it
- [ ] Every entrypoint kind provides an explicit actor
