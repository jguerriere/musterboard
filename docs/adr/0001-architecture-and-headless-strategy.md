# ADR 0001: Architecture and headless strategy

- **Status:** Accepted
- **Date:** 2026-12-16
- **Deciders:** Project maintainers

Architecture decision records (ADRs) capture decisions that are hard to change later. To propose a change to this one, open a Discussion, then a pull request that adds a new ADR which supersedes it.

## Context

Musterboard is a records-and-workflow system: scheduling, enrollment, attendance, certificates and reporting over a relational data model with strict rules (prerequisites, qualifications, approvals, audit). The main risks are getting the domain rules right, keeping the data trustworthy, and attracting enough contributors to finish and maintain it. Raw performance is not a risk at this scale (about 100,000 people and a few hundred thousand meetings).

We considered three questions:

1. Which language for the backend? Rust was raised because much new agent tooling is written in it.
2. What should the user interface be, given that instructors work on phones at training grounds?
3. Should the system be headless and agent-first, so AI agents and other systems can use it, not just people?

## Decision

### 1. TypeScript end to end, not Rust

- **Backend:** TypeScript on Node.js, with a typed HTTP framework (Fastify or Hono), validated request and response schemas (Zod), and the OpenAPI spec generated from those schemas.
- **Database:** PostgreSQL, with migrations and a typed query layer (Drizzle or Prisma; to be settled in the first milestone). UUID keys, row versioning, and an audit log written in the same transaction as each change.
- **Jobs:** a Postgres-backed queue (pg-boss or Graphile Worker) for notifications, waitlist promotion, reminders, exports and PDF rendering. No extra infrastructure.

Why not Rust:

- The hard parts here are business rules and workflows, not CPU or memory. Rust's speed and safety pay off in agent runtimes, CLIs and systems code; they add little to a CRUD-and-workflow web app.
- Contributor pool. Far more developers, and the people most likely to volunteer for a public-safety project, can contribute to TypeScript than to Rust. One language across API, UI and MCP server lowers the bar further.
- Shared types. The same schemas validate the API, type the UI, generate the OpenAPI spec, and define the MCP tools.
- Agent tooling is not Rust-only. The official MCP SDK has first-class TypeScript support, and the agent ecosystem works over HTTP and MCP regardless of server language.

If a component later needs native speed (for example a large import or report engine), it can be written in Rust behind a clear interface without changing this decision.

### 2. UX layer: one React installable web app

- **React** with **Vite** (or Next.js if server rendering proves useful), **TanStack Query** for API data, and **Tailwind CSS** with **shadcn/ui** on Radix primitives for accessible components.
- One responsive **Progressive Web App** for every role. No native iOS or Android apps in the first release. Field screens (attendance, today's classes, certificates) are mobile-first and work offline with a service worker and IndexedDB. See [ux-and-mobile.md](../ux-and-mobile.md).
- The UI is a client of the public API. It gets no private shortcuts, so anything a person can do, an integration or agent can do through the same rules.
- Certificates render to PDF server-side from HTML templates (headless Chromium via Playwright).

### 3. Headless and agent-first

The system is designed in three layers:

```
 Web app (PWA)      MCP server (agents)      Integrations (website feed, payroll, state reporting)
        \                  |                         /
         +---------- Public REST API (OpenAPI) -----+
                           |
         Domain services (rules, workflows, audit, permissions)
                           |
                      PostgreSQL
```

- **API first.** Every capability is defined first as an API operation with an OpenAPI description, then built into the UI. The spec is published with each release and used to generate typed clients.
- **MCP server.** A separate package exposes task-level tools to AI agents using the Model Context Protocol, for example: "show my classes this week", "find qualified, available instructors for this meeting", "draft an offering from a course version", "list registrations waiting for my approval", "explain why this student fails the prerequisite check". Tools map to API calls; they do not touch the database directly.
- **Agents act as a person.** An agent always runs with a signed-in user's token and gets exactly that user's permissions. There is no superuser agent.
- **Humans confirm high-impact actions.** Issuing certificates, overrides, bulk cancellations, merges and deletions return a pending action that a person must confirm in the UI. Read and draft actions can run directly.
- **Everything is audited.** The audit log records whether each change came from the web app, the API or an agent, and which user it acted for.
- **Webhooks and events.** Key events (enrollment approved, meeting cancelled, certificate issued) are published as webhooks so other systems can react without polling.

### 4. Sign-in, email and calendar integrations

- **Authentication** with a maintained TypeScript auth library (Better Auth or Auth.js) supporting Microsoft and Google sign-in over OpenID Connect, email and password, magic links, passkeys and MFA. Generic OIDC and SAML can be added for other identity providers.
- **Email** through one adapter interface with implementations for Microsoft 365 (Graph), Google Workspace and Gmail, generic SMTP, and email API providers. The academy picks one in settings.
- **Calendar** through an iCal feed for everyone, plus optional two-way sync with Google Calendar and Microsoft Outlook using the same Microsoft and Google connections.

### 5. Deployment portability

- Everything ships as container images configured only by environment variables (twelve-factor style).
- **Railway** is the documented default because it hosts the app, worker, PostgreSQL, storage and backups with one provider and one bill.
- The same images run with **Docker Compose** on any server, or on Azure, Google Cloud, AWS or another container host. File storage uses an S3-compatible interface so any provider or a local volume works.
- No provider-specific services are required. See [deployment.md](../deployment.md).

### Repository layout (target)

```
apps/web          React PWA
apps/api          HTTP API and OpenAPI spec
packages/domain   business rules (prerequisites, completion, staffing) with unit tests
packages/db       schema, migrations, seed data
packages/mcp      MCP server
packages/sdk      generated TypeScript client
docs/             requirements, ADRs
sample-data/      fake data only
```

Monorepo managed with pnpm workspaces. Tests: Vitest for unit tests, Playwright for end-to-end tests and mobile emulation, axe for accessibility checks. CI on GitHub Actions. Local development and self-hosting with Docker Compose.

## Consequences

- Contributors need only TypeScript and SQL to work anywhere in the codebase.
- The API and its spec become the product's main contract; breaking changes need versioning.
- Building every feature API-first is slightly slower at the start, but it makes the agent interface and integrations nearly free later.
- Agent features stay safe by construction because they cannot do anything the user could not do, and risky actions need a human.
- If performance limits appear, they are most likely in reports and imports, which can be optimized in SQL or moved to a separate worker.

## Alternatives considered

| Option | Why not chosen |
|---|---|
| Rust backend (Axum) with TypeScript UI | Two languages, smaller contributor pool, slower iteration on business rules, no meaningful performance need |
| Python (Django or FastAPI) | Strong option with a good admin UI, but two languages again and weaker shared typing with the UI and MCP server |
| Native mobile apps | Extra codebases and app-store releases; field tasks work well in a mobile browser and PWA |
| Server-rendered UI only (no public API) | Would make the agent and integration strategy an afterthought |
| Agent-only interface (no traditional UI) | Academy staff, instructors and students need reliable screens; agents are an additional interface, not a replacement |
