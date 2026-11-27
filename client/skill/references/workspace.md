# Client Workspace Slice

Use this slice when client work occurs in a workspace, consumes internal packages, or would create/change package boundaries.

## Equal Topologies

Single-project and monorepo layouts are equal canonical mappings. Preserve the detected topology and the client dependency stack:

```text
view -> query/state adapter -> feature API -> generated API client -> network
```

```text
client role                  single project                 monorepo when activated
-----------                  --------------                 -----------------------
routes/features/common       src/*                          apps/<client>/src/*
wire contracts               lib/api.ts, shared/kernel,    packages/contracts/<module>
                             module shared/contracts
cross-runtime pure rules     module shared domain           packages/domain/<module>
shared UI                    components                     packages/ui/<ui-system>
composition root             app-owned runtime              remains app-owned
configuration boundary      app-owned build/runtime         remains app-owned
```

Do not extract app-local client features merely because a workspace exists. Domain and UI packages require genuine cross-package consumers. When a new server-backed module activates cross-package contracts through the monorepo package convention, the client consumes the contract package through public exports. That package holds the module's records, payload schemas, public errors, and HTTP API group; the kernel's shared ids, actor, cross-module errors, pagination, and transport-gate keys form a contract package of their own. The serving deployable composes the groups into the root API definition, and the client imports that same definition to derive its client. A contract package must stay browser-safe: it depends only on Effect's core, schema, and HTTP API definition modules, never on SQL, platform, or HTTP server modules, handler builders, layers, configuration, secrets, or capability/adapter packages.

Resolve placement of an activated role in order: an explicit request to keep app-local or migrate; a cohesive existing module owner, including an app-local one; otherwise the monorepo package convention for a new module. Do not split one module between app-local and package ownership, and never create empty or speculative packages.

## Allowed Imports

A client application may import intentional exports from contract, explicit cross-runtime domain, UI, and tooling packages. It never imports server capability packages, repositories, provider adapters, server composition, environment modules, entities, or internal commands.

Tooling packages are declared development dependencies and remain orthogonal to the runtime onion; they never import client or server application code.

Each client deployable owns its executable `BrowserBuildConfig` schema and optional `BrowserRuntimeConfig` resource boundary. It may consume shared packages through narrow normalized options or ports; it never imports another app's environment module or a shared root environment. Workspace task policy accounts for output-affecting build inputs separately from application validation. Source-map publication, deployment, and similar external side effects use separate execution that is not suppressed by restoring cached build outputs.

Contracts and domain are siblings: serialized contract types do not become domain models, and domain packages do not depend on transport contracts. Feature APIs or explicit mappers translate at the client boundary.

## Coordination

`$client` owns files inside resolved client app/package boundaries. `$monorepo` owns package creation, manifests, exports, workspace dependency edges, shared task coordination, and atomic changes spanning packages.

If a client scaffold requires a new or changed package boundary:

```text
stop before client writes
  -> resolve cross-package plan through monorepo scaffolding
    -> resume client roles inside approved boundaries
```

Retrieve version-matched official build-system/framework guidance for exact package consumption, transpilation, task, or build behavior. Do not copy frozen tool syntax into this slice.
