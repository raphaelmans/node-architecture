# Endpoint Naming

> One name per operation. The group and endpoint names in the `HttpApi` definition become the client method, the OpenAPI operation id, the controller method, and the span name.

## Canonical Identity

An operation's identity is `<group>.<endpoint>`, for example `users.getById`.

| Derived from the definition | Result for `HttpApiGroup.make("users")` + `HttpApiEndpoint.get("getById", "/:id")` with `.prefix("/users")` |
| --- | --- |
| Generated client method | `client.users.getById({ params: { id } })` |
| OpenAPI `operationId` | `users.getById` |
| HTTP method and path | `GET /users/{id}` |
| Handler key | `handlers.handleAll({ getById: ... })` |

Named by convention to match:

| Artifact | Name |
| --- | --- |
| Controller method | `UserController.get` / `getById` |
| Span | `UserController.getById` (`Effect.fn` name) |
| Client query key | `["users", "getById", id]` |

Renaming a group or endpoint changes the generated client and the operation id. Treat it as a contract change.

## Group Names

- One group per module, named as the plural resource: `users`, `orders`, `invitations`.
- Lower camel case, no verbs, no version numbers.
- A module with a distinct admin or internal surface uses a second group (`usersAdmin`) with its own middleware, not flags on the first.
- A group marked `topLevel` puts its endpoints on the client root (`client.health()`), and its operation ids drop the group prefix. Reserve it for a small system group.

## Endpoint Names

Lower camel case verbs describing the operation, not the HTTP method.

| Operation | Endpoint name | Method and path |
| --- | --- | --- |
| List or search a collection | `list` | `GET /users` |
| Fetch one | `getById` (or `getBy<Key>`) | `GET /users/:id` |
| Create | `create` | `POST /users` |
| Partial update | `update` | `PATCH /users/:id` |
| Replace | `replace` | `PUT /users/:id` |
| Delete | `remove` | `DELETE /users/:id` |
| Domain action on one resource | The domain verb: `archive`, `approve`, `resendInvitation` | `POST /users/:id/archive` |
| Current actor's resource | `me`, `listMine` | `GET /users/me` |

- Prefer an explicit domain verb over a generic `update` when the operation has its own rule, authorization, or side effect.
- Queries are `GET` and never change state. Commands are `POST`, `PATCH`, `PUT`, or `DELETE`. This is the command/query split the client relies on for caching.
- Avoid vague names: `handle`, `process`, `do`, `manage`, `data`.

## Paths

- Plural, lower-case, hyphenated resource segments: `/purchase-orders`.
- Set the resource prefix once on the group with `.prefix("/users")`; endpoint paths are relative to it.
- Path parameters are named for what they identify (`:id` within a single-resource group, `:orderId` when nested) and decoded through the branded id schema.
- Nest only for true ownership and at most one level: `/organizations/:organizationId/members`. Otherwise filter with a query parameter.
- Actions that are not CRUD are a `POST` to a verb sub-path of the resource.
- Version, when needed, with a prefix on the root API or a new group, not per endpoint.

## Choosing Service or Use Case Does Not Change the Name

The name describes the operation, not its implementation.

```text
profiles.create   handler -> ProfileController.create -> CreateProfile use case
                                                           ├─ UserService
                                                           └─ ProfileService -> ProfileRepository

profiles.update   handler -> ProfileController.update -> ProfileService -> ProfileRepository
```

## Checklist

- [ ] Group is the plural resource; endpoint is a camel-case operation verb
- [ ] Controller method, span name, and client query key use the same operation name
- [ ] Reads are `GET`; state changes are not
- [ ] Domain actions use a domain verb and a verb sub-path
- [ ] Resource prefix is set once on the group
- [ ] No rename of a shipped group or endpoint without treating it as a breaking change

## References

- [API Contracts (Schema-First)](./api-contracts-schema-first.md)
- [OpenAPI Operation Object](https://spec.openapis.org/oas/latest.html#operation-object)
