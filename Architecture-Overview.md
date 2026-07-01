# Architecture Overview

Yosemite Crew is a `pnpm` + Turborepo monorepo. This page is a map, not a manual — for anything that changes with the code (exact configs, commands, decisions), it links to the source of truth in the [main repo](https://github.com/YosemiteCrew/Yosemite-Crew) rather than duplicating it here.

## Monorepo layout

```
apps/
  backend/       API server — the source of truth for all business logic
  frontend/      Next.js web app (PIMS — Practice Information Management System)
  mobileAppYC/   React Native mobile app (pet owners)
  desktop/       Electron PIMS desktop shell
  dev-docs/      Docusaurus developer portal (API reference / OpenAPI)
packages/
  database/      Prisma schema, migrations, and the Postgres client
  fhir/           FHIR R4 generated types and compatibility helpers
  fhirtypes/      FHIR type definitions
  auth/           Shared auth helpers
  types/          Shared TypeScript types
  lib/            Shared errors and reusable utilities
  design-tokens/  Shared design tokens
```

Full detail (build tooling, workspace commands): [CONTRIBUTING.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/CONTRIBUTING.md).

## What makes this different from a generic PMS

Two things shape most of the interesting engineering decisions here:

- **Multi-tenant clinic data with financial and clinical records** — invoices, payments, SOAP notes, appointments all need relational integrity and org-scoped access control, not just document storage.
- **FHIR-oriented interoperability** — `packages/fhir` / `packages/fhirtypes` model clinical data against FHIR R4 so it can eventually interoperate with external lab/EHR systems rather than being locked into a proprietary schema.

## Data layer

The backend is mid-migration from MongoDB (Mongoose) to PostgreSQL (Prisma) — not a completed cutover. It runs behind a `READ_FROM_POSTGRES` flag with per-entity dual-write during the transition. The full reasoning and current state (what's migrated, what isn't, what "done" looks like) is documented in [ADR-0001](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/adr/0001-postgres-prisma-source-of-truth.md) — read that rather than assuming either store is exclusively in use.

## Payments

Clinics are the merchant of record on Stripe (Standard Connect, direct charges) — the platform never holds clinic funds and takes no platform fee. See [ADR-0002](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/adr/0002-stripe-direct-charges-merchant-of-record.md) for why, including why Adyen was evaluated and dropped in favor of CareCredit/Scratchpay for financing.

## Request flow (simplified)

```mermaid
flowchart LR
    subgraph Clients
        FE[apps/frontend<br/>Next.js web]
        MOB[apps/mobileAppYC<br/>React Native]
        DESK[apps/desktop<br/>Electron]
    end

    subgraph Backend
        API[apps/backend<br/>API server]
    end

    subgraph Data
        PG[(Postgres<br/>via Prisma)]
        MDB[(MongoDB<br/>legacy, dual-write)]
    end

    STRIPE[Stripe Connect<br/>clinic accounts]

    FE --> API
    MOB --> API
    DESK --> API
    API --> PG
    API -. flag-gated .-> MDB
    API --> STRIPE
```

## Related repos

- [SuperAdmin](https://github.com/YosemiteCrew/SuperAdmin) — internal admin panel, separate repo, own ADR log ([docs/adr](https://github.com/YosemiteCrew/SuperAdmin/tree/main/docs/adr)). Auth-only persistence (SuperTokens), no dedicated database.

## Where to go next

- [Getting Started](./Getting-Started) — run it locally.
- [Architecture Decision Records](./Architecture-Decision-Records) — why it's built this way.
- [Contributing & Governance](./Contributing-and-Governance) — how changes land.
