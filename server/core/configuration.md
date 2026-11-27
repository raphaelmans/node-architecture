# Server Configuration Boundaries

> Treat external configuration as a deployable-owned adapter: declare it with `Config`, materialize it once at the composition root, and hand narrow values inward.

## Configuration Surfaces

| Surface | Consumer | Materialization | Visibility |
| --- | --- | --- | --- |
| `PrivateBuildConfig` | Artifact-producing build work | While producing the artifact | Private |
| `ServerRuntimeConfig` | Server, worker, job runner, or function | At its runtime composition boundary | Private |

The host supplies these values. Application code does not fetch or refresh environment-backed configuration over HTTP.

## The Executable Schema Is a `Config`

Each deployable declares the external values it consumes as an Effect `Config` and exposes the result as a service. The `Config` value is the executable environment schema: it names each variable, its type, default, and requiredness.

```typescript
// src/lib/shared/infra/config.ts
import { Config, Context, Effect, Layer, Redacted } from "effect"

type BillingConfig =
  | { readonly enabled: false }
  | { readonly enabled: true; readonly secretKey: Redacted.Redacted; readonly webhookSecret: Redacted.Redacted }

const Billing = Config.Boolean("BILLING_ENABLED").pipe(
  Config.withDefault(false),
  Config.flatMap((enabled): Config.Config<BillingConfig> =>
    enabled
      ? Config.map(
        Config.all({
          secretKey: Config.Redacted("STRIPE_SECRET_KEY"),
          webhookSecret: Config.Redacted("STRIPE_WEBHOOK_SECRET")
        }),
        (stripe) => ({ enabled: true, ...stripe })
      )
      : Config.succeed({ enabled: false })
  )
)

const schema = Config.all({
  port: Config.Port("PORT").pipe(Config.withDefault(3000)),
  databaseUrl: Config.Redacted("DATABASE_URL"),
  logLevel: Config.LogLevel("LOG_LEVEL").pipe(Config.withDefault("Info")),
  otlpEndpoint: Config.option(Config.URL("OTEL_EXPORTER_OTLP_ENDPOINT")),
  billing: Billing
})

export class ServerRuntimeConfig extends Context.Service<ServerRuntimeConfig, Config.Success<typeof schema>>()(
  "app/ServerRuntimeConfig"
) {
  static readonly layer = Layer.effect(ServerRuntimeConfig, Effect.gen(function*() {
    return yield* schema
  }))
}
```

A schema:

- declares only application-owned variables for one lifecycle surface;
- ignores unrelated ambient variables;
- returns only declared, normalized fields under framework-neutral names;
- fails with a `ConfigError` that names the variable and the expectation, never the supplied value; and
- is the source of truth for requiredness, optionality, defaults, and modes.

Secrets are `Config.Redacted`. A `Redacted` value prints as `<redacted>` in logs, errors, and JSON; unwrap it with `Redacted.value` only at the call that needs the secret.

A framework, platform, or tool may read undeclared ambient variables itself. When application composition starts depending on one, add it to the schema.

## Configuration Modes

An optional capability uses an explicit mode, as `Billing` does above. Enabling the mode requires every value the capability needs; a missing unrelated variable neither enables nor disables it. The composition root branches on the mode to decide which layer to provide:

```typescript
const BillingLive = Layer.unwrap(Effect.gen(function*() {
  const { billing } = yield* ServerRuntimeConfig
  return billing.enabled ? StripeBilling.layer(billing) : Billing.layerDisabled
}))
```

## Lifecycle Validation

```text
build host values   -> PrivateBuildConfig schema  -> build work that depends on them
runtime host values -> ServerRuntimeConfig layer  -> runtime composition -> accept traffic or work
```

- `ServerRuntimeConfig.layer` sits at the bottom of the composition root, so a missing or malformed value fails startup before the server listens. Nothing reads configuration lazily on a request path.
- Do not validate runtime-only secrets during a build that does not consume them. A value that can change a build artifact belongs to `PrivateBuildConfig`, validated by the build entrypoint with its own `Config`.
- When one variable is consumed in both lifecycles, define its `Config` once inside the deployable and compose it into both schemas. Each lifecycle still validates its own host-injected value.
- Credentials that only authorize publication or deployment are task-execution inputs, not `PrivateBuildConfig`. See [Monorepo Environment Ownership](../../monorepo/core/environment.md).
- Configuration for a lazily activated job may be a separate schema and layer provided only to that job, so its failure does not block unrelated startup.

## Injecting Inward

```text
DATABASE_URL
  -> ServerRuntimeConfig.databaseUrl
  -> composition root: the SQL client layer
  -> SqlClient
  -> repositories
```

- Only the composition root, and infrastructure layers built there, yield `ServerRuntimeConfig`.
- Controllers, use cases, services, repositories, and contracts never import the configuration service, `Config`, or `process.env`. They depend on a service that was built from configuration, or receive a focused value through their layer constructor.
- A reusable package exposes a layer constructor that takes normalized options (`StripeBilling.layer({ secretKey })`). It does not name environment variables or read the environment.

Build a layer from configuration with `Layer.unwrap`, as `BillingLive` does in [Configuration Modes](#configuration-modes). The SQL client layer is built the same way; see [Effect SQL](../runtimes/nodejs/libraries/effect-sql/README.md).

## Providers

`Config` reads from the current `ConfigProvider`, which defaults to the process environment. Replace it rather than mutating `process.env`:

```typescript
// tests
const TestConfig = ConfigProvider.layer(
  ConfigProvider.fromUnknown({ DATABASE_URL: "postgres://localhost/test", BILLING_ENABLED: "false" })
)
```

`ConfigProvider.fromDotEnv` and `fromDir` (mounted secret files) are available for local development and container platforms. Choose the provider in the entrypoint, not in application code.

## Documentation and Tests

The `Config` schemas are authoritative. A committed `.env.example` is a checked projection of every environment-backed schema the deployable owns, grouped by lifecycle, with safe placeholders and no real credentials.

Verify:

- valid, missing, malformed, defaulted, and mode-dependent cases by running the schema against `ConfigProvider.fromUnknown`;
- schema-to-example key parity;
- that startup fails before listening when a required value is absent;
- that a failure message contains the variable name and not its value; and
- that no inward layer imports the configuration service.

## Related Docs

- [Server Conventions](./conventions.md)
- [Server Scaffolding Contract](./scaffolding.md)
- [Next.js Environment Configuration](../runtimes/nodejs/frameworks/nextjs/environment-variables.md)
- [Client Configuration Boundaries](../../client/core/configuration.md)
- [Monorepo Environment Ownership](../../monorepo/core/environment.md)
