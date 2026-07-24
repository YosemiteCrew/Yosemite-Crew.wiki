# Data Layer and Persistence

How Yosemite Crew stores data, and the migration that reshaped it. The **decision** behind this is [ADR-0001](ADR-0001-Postgres-Prisma); this page is the current-state view.

## The system of record: PostgreSQL + Prisma

- **Primary database:** PostgreSQL, accessed via **Prisma ORM**. The Prisma schema and migrations live in `packages/database` (`prisma/schema.prisma`), the one place the schema is defined.
- **Prisma Migrate is the schema source of truth.** Schema changes ship as migrations, not hand-edited SQL or ad-hoc console changes.
- **Hosting:** the managed Postgres runs on **Supabase**, but the app talks to it as plain Postgres through the `DATABASE_URL` connection string — there is **no Supabase SDK** and no Supabase-specific coupling. Swapping the host is a connection-string change.
- **Client pattern:** a single `PrismaClient` singleton (guarded against hot-reload duplication in development) is shared across the backend.

## The retired store: MongoDB (removed)

The backend originally persisted everything in **MongoDB via Mongoose**. That store is now **fully retired**: PR [#1819](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1819) (merged 2026-07-18) deleted the dual-write/read-switch scaffold, the Mongo connection code (`apps/backend/src/config/db.ts`), all 29 remaining Mongoose models, and the `mongoose` dependency from `apps/backend/package.json`. **PostgreSQL + Prisma is the sole system of record.** Issue [#1818](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1818) stays open only for follow-ups.

### How the migration worked (historical)

During the transition, a MongoDB connection was only opened when `READ_FROM_POSTGRES` was **not** `"true"`; individual services checked that flag to choose which store to read, and a `shouldDualWrite` flag to optionally write both. Each entity migrated independently — **dual-write → flip reads to Postgres → remove the Mongo write path and Mongoose model** — and the final backfill ran **Mongo-primary → Prisma-backfill** before the scaffold came out.

```mermaid
flowchart LR
    W[Service write] --> D{shouldDualWrite? — historical}
    D -- yes --> PG[(Postgres via Prisma)]
    D -- yes --> M[(MongoDB via Mongoose — removed)]
    D -- no --> PG
    R[Service read] --> F{READ_FROM_POSTGRES? — historical}
    F -- true --> PG
    F -- false --> M
```

**Definition of done** (from [ADR-0001](ADR-0001-Postgres-Prisma)) — all met by PR #1819: `READ_FROM_POSTGRES` removed (Postgres unconditional), all Mongoose models and Mongo connection code deleted, `mongoose` removed from `apps/backend/package.json`.

## Why relational

As the product grew into multi-tenant clinic data with financial records and cross-entity joins (org scoping, RBAC, invoice ↔ appointment ↔ inventory), the document model pushed consistency and tenant-scoped querying into application code. Postgres moves foreign keys, joins, and relational integrity into the database. Full rationale and the trade-offs accepted during the migration (two live stores, non-transactional dual-write, a single global flag): [ADR-0001](ADR-0001-Postgres-Prisma).

## Schema shape

The Prisma schema is large (70+ models, 50+ enums) covering organizations, companions, appointments, SOAP/vitals/prescriptions, inventory, services/packages, invoices/finance, tasks, forms/documents, and RBAC. The per-subsystem [Backend deep dives](Backend-Overview) walk the models that matter for each area; the schema file itself is canonical.

## Async work and caching

- **Jobs:** `BullMQ` (Redis-backed) runs async work — lab syncs, reminders, notifications. See [Backend: Realtime, Chat, Jobs](Backend-Realtime-Chat-Jobs).
- **Cache / queues:** Redis backs the BullMQ job queues and caching. The Socket.IO org-event bus described in [Realtime and Notifications](Realtime-and-Notifications) is a proposed design, **not yet wired**. A broader caching strategy is a tracked [future-scope item](Future-Scope-Register) (#1669).
- **Multi-tenancy primitive:** `packages/database/src/tenant.ts` implements schema-per-tenant provisioning for the developer platform — see [Multi-Tenancy and RBAC](Multi-Tenancy-and-RBAC) and [ADR-0004](ADR-0004-Developer-Tenant-Data-Residency).

## Related

- [ADR-0001: Postgres + Prisma](ADR-0001-Postgres-Prisma) · [Backend Overview](Backend-Overview) · [Shared Packages](Shared-Packages) · [MongoDB retirement follow-ups (#1818)](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1818) · [Scaffold removal (PR #1819)](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1819)
