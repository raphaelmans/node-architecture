---
status: accepted
---

# Route AI adapters through controllers

An in-process infrastructure loop with no actor decision may call a service directly, yet agent tools and workflow activities that perform business work must enter application code through a transport-neutral controller, even for an operation with no public endpoint. An AI adapter crosses a trust boundary our own loop does not: a model chooses a tool's arguments, and a workflow activity replays serialized input in another process, possibly days later. We accept a thin, sometimes pass-through controller per internal operation in exchange for one entry shape for every AI-driven call: a declared contract, an explicit actor, one use case or service, and translated errors. It also keeps the agent framework replaceable, because nothing behind the controller knows which engine called it.

## Consequences

- A tool or activity never selects services, receives a container, or reaches a repository. It receives only the controller it calls.
- An operation that already has a public controller is reused, so HTTP, tool, and activity callers cannot drift apart. An internal controller uses a server-only contract and implies no route.
- Pure engine work such as mapping, branching, and suspension performs no business operation and needs no controller.
- The direct-call allowance covers only infrastructure loops with no actor decision. A loop that only hands committed intent to the engine, such as outbox dispatch, is not an AI adapter. Every other entrypoint kind calls a controller ([Controllers](../../server/core/controllers.md#entrypoint-kinds)).
- The activity's actor is an execution identity rebuilt from the run's persisted scope, and the operation re-authorizes it on every business activity.
