# Architecture Skill Consumers

The generated `guides/` bundle is deprecated and `copy-guides.sh` is disabled.

Use [INSTALL-SKILLS.md](./INSTALL-SKILLS.md) to install `$client`, `$server`, `$monorepo`, and `$development`.

## Adopting the `effect` Branch

This branch's skills assume the consuming repository uses Effect 4.x as its server application runtime and for client contracts and transport ([ADR 0010](../docs/adr/0010-adopt-effect-as-the-application-runtime.md)). Install them from the `effect` branch, not `main`, and do not mix skills from both branches in one repository: they give contradictory guidance on contracts, errors, transactions, and dependency wiring.

- A repository still on Zod, tRPC, factories, or Drizzle should keep the `main` skills until it migrates. Migration is a rewrite of the affected modules, planned per module, not an incremental adapter swap.
- The skills state durable rules. The executing agent resolves exact Effect signatures from the installed package's bundled agent guide and type declarations, because several modules in use are marked unstable.
- `$monorepo` and `$development` are largely unchanged; the contract package holds the contract definition and must stay browser-safe.

Then use [Architecture Initialization](./ARCHITECTURE-INIT.md) with `/development init` to create a sectioned reference index and lightweight entrypoint. Detailed conventions remain in their authoritative references and load only when relevant.

## Source Model

- `development/core/`, `development/tools/`, `development/frameworks/`, and `development/runtimes/` own local development guidance; `development/skill/` packages it and `development/skill-maintenance/` checks source drift.

- `client/core/` and `client/frameworks/` remain the canonical authoring documents.
- `server/core/` and `server/runtimes/` remain the canonical server authoring documents.
- `client/skill/references/` contains portable, concern-based derivatives for agents.
- `server/skill/references/` contains the matching server derivatives.
- The sibling `client/skill-maintenance/` and `server/skill-maintenance/` directories flag references that require review after source-doc changes; they are not installed with the skills.

Maintainers follow [Updating Architecture Guidance](./UPDATE-ARCHITECTURE.md) when sources change. The legacy integration files in this directory, [AGENTS.md alignment](./AGENTS-MD-ALIGNMENT.md) and [OpenCode integration](./OPENCODE-INTEGRATION.md), now provide migration pointers only; they are no longer copied into consumer repositories.

## Access and Persistence Leaves

These are references inside the existing skills, not separately installed plugins:

| Work | References to compose |
| --- | --- |
| Organization-backed product workspace | `$server` foundations + [tenancy](../server/skill/references/foundations/tenancy.md) |
| RBAC and branch-scoped access | `$server` security + [authorization](../server/skill/references/security/authorization.md) + [RBAC](../server/skill/references/security/rbac.md); add tenancy for organization scope |
| Node.js or Next.js-hosted server endpoint | The same server policy leaves plus `$server` contracts + runtimes (Effect platform or the Next.js host) |
| Standalone React permission UX | `$client` react + [React access control](../client/skill/references/react/access-control.md) |
| Next.js permission UX and protected rendering | React access control + `$client` nextjs + [Next.js access control](../client/skill/references/nextjs/access-control.md) |
| SQL persistence | `$server` runtimes + data-flow (Effect SQL) |
| Better Auth integration | `$server` runtimes + security + [Better Auth](../server/skill/references/runtimes/better-auth.md); add the chosen database adapter and organization leaves only when needed |
| Model calls, agent or MCP tools, workflow activities | `$server` operations + security + [AI boundaries](../server/skill/references/operations/ai-boundaries.md); add the Effect AI or Effect workflow runtime guidance under `$server` runtimes only when selected |
| Supabase integration/direct persistence | `$server` runtimes + [Supabase](../server/skill/references/runtimes/supabase.md); add data-flow/security as needed |

Better Auth, Effect SQL, and Supabase are independent siblings: load only the selected integrations. Better Auth with Effect SQL requires no Supabase leaf. The access model follows Better Auth conventions without automatically installing it or assuming its teams provide branch-level roles. There is no PostgreSQL leaf; vendor docs own database mechanics. Product workspaces do not activate the `$client`/`$server` `workspace` topology slice unless package topology is involved.
