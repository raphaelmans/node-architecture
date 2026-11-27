# Client, Server, Monorepo, and Development Architecture Documentation

> Source repository for portable architecture guides and installable agent skills derived from them.

This repo documents patterns and conventions, not package versions. Check the target project's `package.json` for actual versions.

## Branch

This is the `effect` branch: an Effect-native variant of `main`. Effect 4.x is the application runtime on the server and the contract, transport, and error substrate on the client. Roles, dependency direction, tenancy, and authorization are the same as on `main`; the mechanisms that realize them differ. [ADR 0010](./docs/adr/0010-adopt-effect-as-the-application-runtime.md) records the decision and its cost. Install skills from this branch only into repositories that have adopted Effect.

## Repo Surfaces

| Surface | Purpose |
| ------- | ------- |
| [server/README.md](./server/README.md) | Canonical backend architecture docs |
| [client/README.md](./client/README.md) | Canonical frontend architecture docs |
| [monorepo/README.md](./monorepo/README.md) | Canonical workspace topology and package-boundary docs |
| [development/README.md](./development/README.md) | Canonical architecture initialization, local startup and origin guidance |
| [development/skill/SKILL.md](./development/skill/SKILL.md) | Installable `$development init` and local setup skill |
| [client/skill/SKILL.md](./client/skill/SKILL.md) | Installable `$client` router derived from the client docs |
| [server/skill/SKILL.md](./server/skill/SKILL.md) | Installable `$server` router derived from the server docs |
| [monorepo/skill/SKILL.md](./monorepo/skill/SKILL.md) | Installable `$monorepo` router derived from the monorepo docs |
| [legacy/README.md](./legacy/README.md) | Historical, non-canonical reference material |
| [consumer/INSTALL-SKILLS.md](./consumer/INSTALL-SKILLS.md) | Install and update the architecture skills in another repository |
| [consumer/README.md](./consumer/README.md) | Consumer source model and which references to compose for access and persistence work |
| [CONTEXT.md](./CONTEXT.md) | Glossary of the canonical terms every doc and skill uses |
| [docs/adr/README.md](./docs/adr/README.md) | Architecture decision records |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | Source-doc and derived-skill maintenance rules |
| [copy-guides.sh](./copy-guides.sh) | Disabled legacy entrypoint with migration guidance |
| [assets/server-architecture-guide.html](./assets/server-architecture-guide.html) | Standalone interactive server architecture guide (stale on this branch) |
| [assets/client-architecture-guide.html](./assets/client-architecture-guide.html) | Standalone interactive client architecture guide (stale on this branch) |
| [Daily Brief worked example](./docs/examples/daily-brief.md) | Source-backed AI product feature and proposed method call tree under the playbook |
| [Mastra reconciliation proposal](./docs/proposals/2026-11-14-mastra-reconciliation.md) | Historical `main`-branch proposal; Mastra is not used on this branch |

The two interactive guides under `assets/` have not been regenerated for this branch. They still describe the `main`-branch stack; the Markdown documents are authoritative.

## Technology Stack

| Layer | Technologies |
| ----- | ------------ |
| Server | Effect 4.x (services, layers, Schema, HTTP API, SQL, logging and tracing), PostgreSQL; Node.js server or a Next.js host |
| Client | Next.js/React, TanStack Query, React Hook Form; Effect Schema contracts and the generated API client behind the feature API; `debug`, optional Sentry |
| Monorepo | Tool-agnostic workspace conventions with a thin, version-resolved Turborepo specialization |
| Testing | Vitest with the Effect test integration (unit), Playwright (E2E) |
| AI | Effect AI model gateway and tools; Effect workflows; both as adapters over application operations |
| Auth | Better Auth, Supabase Auth, or custom auth behind application-owned session and access boundaries |
| Storage | Supabase Storage or custom storage |

## Source Tree

```text
node-architecture/
  client/       canonical frontend docs + portable skill + maintenance metadata
  server/       canonical backend docs + portable skill + maintenance metadata
  monorepo/     canonical workspace docs + thin build-system mappings + portable skill
  development/  architecture initialization + local startup contracts + framework mappings + skill
  legacy/       historical references, not source of truth
  consumer/     skill installation and migration guidance
  docs/adr/     architecture decision records
  assets/       supplemental artifacts
  change-logs/  documentation change history
```

## Quick Start

### Editing Architecture Docs

1. Read [CONTRIBUTING.md](./CONTRIBUTING.md).
2. Start with the relevant canonical index:
   [client/core/README.md](./client/core/README.md), [server/core/README.md](./server/core/README.md), [monorepo/core/README.md](./monorepo/core/README.md), or [development/README.md](./development/README.md).
3. Use the terms defined in [CONTEXT.md](./CONTEXT.md).
4. Keep host-framework, database-driver, and vendor details inside framework/runtime folders. Server core docs are written against Effect; no core doc depends on a host framework, driver, or vendor.
5. Treat [legacy/](./legacy/README.md) as reference-only material.

### Installing the Architecture Skills

1. Read [consumer/INSTALL-SKILLS.md](./consumer/INSTALL-SKILLS.md).
2. Install GitHub path `client/skill` from `raphaelmans/node-architecture` with destination name `client`.
3. Install GitHub path `server/skill` with destination name `server`.
4. Install GitHub path `monorepo/skill` with destination name `monorepo` when working across workspace packages.
5. Invoke `$client`, `$server`, or `$monorepo` with a concern or task, such as `$server contracts review this route` or `$monorepo scaffold slice users/create`.
6. Install `development/skill` with destination name `development`. Use `/development init` to create a sectioned `ARCHITECTURE.md` reference index and minimal agent-entrypoint pointer from applicable installed guidance, or `$development setup nextjs` for dependency installation, scripts, and worktree-aware local origins.

`copy-guides.sh` is disabled. Installable skills are the supported agent-facing distribution path.

## Repository Topology Contract

Single-project and monorepo topologies are equal canonical mappings. The roles and dependency direction stay fixed; physical placement follows repository evidence and the applicable topology guide.

### Single-project mapping

```text
src/
  <routes>/                    metaframework-owned routes (Next.js: app/)
  features/<feature>/          client feature modules
  components/                  shared UI components
  common/                      cross-feature client contracts/utilities
  lib/modules/<module>/shared/contracts/ canonical client/server contract definitions (Schema, HTTP API)
  lib/modules/<module>/shared/ shared pure domain transforms
  lib/modules/<module>/controllers/ transport-neutral server capability boundaries
```

### Monorepo mapping

```text
apps/<client|server|worker>/     deployable application composition roots
packages/contracts/<module>/     serialized client/server contracts when cross-package
packages/domain/<module>/        optional cross-runtime pure domain rules
packages/capabilities/<module>/  portable server application behavior and ports
packages/adapters/<module>-<provider>/ concrete infrastructure implementations
```

See [Monorepo Architecture](./monorepo/core/architecture.md) for activation and dependency rules. A workspace package is not automatically one onion layer.

## Principles

| Principle | Description |
| --------- | ----------- |
| Explicit over implicit | Dependencies and failures appear in types; nothing is ambient |
| Feature-based organization | Co-locate code by domain |
| Type-safe end-to-end | One contract definition drives server, client, and API description |
| Layered architecture | Clear client/server/runtime responsibilities |
| Composition over inheritance | Small focused units composed together |
