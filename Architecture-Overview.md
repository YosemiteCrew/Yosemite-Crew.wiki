# Architecture Overview

Yosemite Crew is a `pnpm` + Turborepo monorepo. This page is the **map**; for anything that changes with the code (exact configs, commands, decisions), it links to the source of truth in the [main repo](https://github.com/YosemiteCrew/Yosemite-Crew) or the deeper wiki pages rather than duplicating it here.

> For code-level, ask-anything answers, the auto-generated [DeepWiki](https://deepwiki.com/YosemiteCrew/Yosemite-Crew) indexes the current source. This page and its children give the curated, decision-level view.

## What we are building

An **open-source, FHIR-oriented, multi-species veterinary Practice Management System** designed as infrastructure: the developer portal is a first-class product, and integrations (labs, payments, AI, email) plug in behind stable interfaces rather than being hard-wired. Two properties shape most of the interesting engineering decisions:

- **Multi-tenant clinic data with financial and clinical records** — invoices, payments, SOAP notes, appointments, controlled-substance logs all need relational integrity and org-scoped access control, not just document storage. See [Multi-Tenancy and RBAC](Multi-Tenancy-and-RBAC).
- **Interoperability-first** — clinical entities model against FHIR R4 so data can interoperate with external lab/EHR systems rather than being locked into a proprietary schema. See [FHIR and Interoperability](FHIR-and-Interoperability).

### The "agnostic everything" principle

A recurring design rule: external vendors sit behind an interface, so no single vendor is load-bearing.

| Concern | Boundary | Implementations |
|---------|----------|-----------------|
| Auth | provider-neutral guard ([ADR-0003](ADR-0003-Auth-Boundary-SuperTokens)) | SuperTokens (current, self-hosted, via `@yosemite-crew/auth`); Cognito + Firebase (legacy, grace-window token verifiers only) |
| Payments | `PaymentProviderPort` ([ADR-0002](ADR-0002-Stripe-Direct-Charges)) | Stripe (direct charges); CareCredit / Scratchpay (financing) |
| Labs | `LabOrderAdapter` | IDEXX (live), Antech / in-house (planned) |
| AI | `IAIProvider` | Anthropic, OpenAI (bring-your-own key) |
| Email | `IMailer` | provider-swappable |

## Monorepo layout

```
apps/
  backend/       API server - the source of truth for all business logic (Express, Prisma)
  frontend/      Next.js web app (PIMS - Practice Management System) + public/marketing site
  mobileAppYC/   React Native mobile app (pet owners)
  desktop/       Electron PIMS desktop shell
  dev-docs/      Docusaurus developer portal (API reference / OpenAPI)
packages/
  database/      Prisma schema, migrations, Postgres client, tenant provisioning
  fhir/          FHIR R4 converters and compatibility helpers
  fhirtypes/     FHIR type definitions
  auth/          Shared auth helpers
  types/         Shared TypeScript types (incl. the realtime event contract)
  lib/           Shared errors and reusable utilities
  design-tokens/ Shared design tokens (web + mobile)
```

Full build tooling and workspace commands: [CONTRIBUTING.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/CONTRIBUTING.md) and [monorepo-ops](Getting-Started). Per-app deep dives: [Backend](Backend-Overview) · [Frontend](Frontend-Overview) · [Mobile](Mobile-Overview) · [Desktop](Desktop-PIMS-Shell) · [Developer Portal](Developer-Portal).

## Technology at a glance

- **Language:** TypeScript everywhere. **Monorepo:** pnpm workspaces + Turborepo.
- **Backend:** Node.js + Express, layered Router → Controller → Service → Model, Zod validation, Winston logging, BullMQ jobs. See [Backend Overview](Backend-Overview).
- **Database:** PostgreSQL via Prisma (Supabase-hosted managed Postgres; accessed through the connection string, no Supabase SDK). The legacy MongoDB store was retired — its migration scaffold was removed in PR [#1819](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1819) (merged 2026-07-18). See [Data Layer](Data-Layer-and-Persistence) and [ADR-0001](ADR-0001-Postgres-Prisma).
- **Web:** Next.js + React, Zustand for state. **Mobile:** React Native, Redux Toolkit.
- **Realtime:** Redis Pub/Sub event bus → Socket.IO (web) + FCM (mobile). See [Realtime and Notifications](Realtime-and-Notifications).
- **Infra:** AWS; Redis for cache and the event bus/queues.

## Request flow (simplified)

```mermaid
flowchart LR
    subgraph Clients
        FE[apps/frontend<br/>Next.js web PIMS]
        MOB[apps/mobileAppYC<br/>React Native]
        DESK[apps/desktop<br/>Electron]
        DEV[Third-party apps<br/>Developer API]
    end

    subgraph Backend[apps/backend]
        API[Express API<br/>Router-Controller-Service]
        JOBS[BullMQ workers]
    end

    subgraph Data
        PG[(Postgres<br/>via Prisma)]
        REDIS[(Redis)]
    end

    STRIPE[Stripe Connect<br/>clinic accounts]
    STREAM[Stream Chat]
    FCM[FCM push]

    FE --> API
    MOB --> API
    DESK --> API
    DEV --> API
    API --> PG
    API --> STRIPE
    API --> STREAM
    STREAM --> FE
    STREAM --> MOB
    API --> FCM --> MOB
    API --> JOBS --> REDIS
```

## How the pieces connect

- **The backend is the single source of business logic.** Web, mobile, desktop, and third-party developer apps are all clients of the same API. Clinical and financial rules live server-side, never in a client.
- **Postgres/Prisma is the sole system of record.** The incremental migration from MongoDB completed, and its dual-write/read-switch scaffold was removed in PR [#1819](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1819) (merged 2026-07-18) ([ADR-0001](ADR-0001-Postgres-Prisma); follow-ups tracked in [#1818](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1818)).
- **Chat runs on Stream Chat, push on FCM, and background automation on BullMQ** (Redis-backed). A Redis/Socket.IO org-event bus for browser live-sync is designed but not yet wired ([Realtime](Realtime-and-Notifications)).
- **Money never touches the platform** — clinics are the merchant of record on their own Stripe accounts ([ADR-0002](ADR-0002-Stripe-Direct-Charges)).

## Related repositories

- **[SuperAdmin](SuperAdmin)** — internal admin/governance panel, separate repo, its own [ADR log](SuperAdmin-ADR-0001-Audit-Log). Auth-only persistence (SuperTokens), no dedicated database.

## Where to go next

- [Getting Started](Getting-Started) — run it locally.
- [ADR Index](ADR-Index) — why it is built this way.
- [Data Layer](Data-Layer-and-Persistence) · [Auth & Identity](Authentication-and-Identity) · [Payments](Payments-Architecture) · [Realtime](Realtime-and-Notifications) · [FHIR](FHIR-and-Interoperability) · [Multi-Tenancy & RBAC](Multi-Tenancy-and-RBAC) · [Shared Packages](Shared-Packages).
