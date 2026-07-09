# Backend Overview

`apps/backend` is the **single source of business logic** — every client (web, mobile, desktop, developer API) calls it. Express + Prisma (Postgres), layered **Router → Controller → Service → Model**, with Zod/class-validator validation, Winston logging, and BullMQ jobs. The code under `apps/backend/src` is canonical.

> Subsystem pages: [Organizations & Companions](Backend-Organizations-and-Companions) · [Appointments & Scheduling](Backend-Appointments-and-Scheduling) · [Billing, Invoices, Subscriptions](Backend-Billing-Invoices-Subscriptions) · [Forms, E-Sign, Documents](Backend-Forms-ESign-Documents) · [Tasks, Observations, Inventory](Backend-Tasks-Observations-Inventory) · [Users, RBAC, Dashboard](Backend-Users-RBAC-Dashboard) · [Realtime, Chat, Jobs](Backend-Realtime-Chat-Jobs) · [Integrations](Backend-Integrations) · [Testing](Backend-Testing).

## Stack

Express 4.21, Prisma 5.22 over Postgres (`@yosemite-crew/database`), Mongoose 8 (legacy, mid-retirement), **Zod** + **class-validator** for validation, **Winston** logging, **BullMQ** jobs (Redis), **Stripe**, **Stream Chat** for realtime, plus AWS (Cognito, S3, SES, Pinpoint), `firebase-admin`, and SuperTokens via `@yosemite-crew/auth`.

## Entry points

- **`src/main.ts`** — `startServer()`: `connectDB()` → `initQueues()` → `configureStreamUploadPolicy()` → `createApp()` → `app.listen()`. Importing `./workers` starts the BullMQ workers.
- **`src/app.ts`** — `createApp()` builds the Express app: SuperTokens init (when enabled), `helmet()`, global rate limiting, **raw-body webhook routes registered before `express.json()`** (Stripe, Stripe Connect, Documenso, Finance, Stream), then file upload, CORS (dev only), JSON, mongo-sanitize, `registerRoutes(app)`, `/health`, and the SuperTokens error handler.

## The Router → Controller → Service → Model flow

All routers register in **`src/routers/index.ts`** via `registerRoutes(app)`. Two namespace conventions:

- **`/fhir/v1/<resource>`** — FHIR-facing resources (organization, companion, appointment, invoice, task, template, encounter, …), emitting/consuming FHIR R4 (`@yosemite-crew/fhir`).
- **`/v1/<resource>`** — plain REST (document, stripe, finance, prescriptions, inventory, chat, notification, …).

A traced example — **create an appointment from the PMS** (`POST /fhir/v1/appointment/pms`):

```mermaid
flowchart LR
    R["appointment.router.ts<br/>authorizeCognito -> withOrgPermissions -> requirePermission"]
    C["appointment.prisma.controller.ts<br/>createFromPms (Zod parse)"]
    S["appointment.prisma.service.ts<br/>createAppointmentFromPms (prisma.$transaction)"]
    M[("Prisma models<br/>@yosemite-crew/database")]
    R --> C --> S --> M
```

Controllers parse/validate input and translate service errors to HTTP; services hold business logic (often in `prisma.$transaction`) and throw typed errors carrying a `statusCode`; models are Prisma (with legacy Mongoose equivalents during migration).

## Cross-cutting concerns

- **Validation** — two coexisting styles: **Zod** schemas declared and `.parse()`d inside controllers/services (heaviest in FHIR/Prisma controllers), and **class-validator DTOs** via `middlewares/validation.ts` (`validateAndSanitizeDTO(DTOClass)`), with DTO classes in `@yosemite-crew/types`.
- **Auth** — `middlewares/auth.ts`: `authorizeCognito` (web, Cognito JWT via JWKS) and `authorizeCognitoMobile` (Cognito or Firebase, auto-detected). Web session + MFA use SuperTokens (`requireAuth`/`verifySession` from `@yosemite-crew/auth`). See [Authentication and Identity](Authentication-and-Identity).
- **RBAC** — `middlewares/rbac.ts`: `withOrgPermissions()` resolves the caller's `UserOrganization` mapping and computes effective permissions; entity-scoped variants (`withAppointmentOrgPermissions`, `withInvoiceOrgPermissions`, …) derive the org from a resource id; `requirePermission(...)` enforces. See [Users, RBAC, Dashboard](Backend-Users-RBAC-Dashboard).
- **Logging** — `utils/logger.ts`, a Winston singleton (colorized in dev, JSON otherwise, circular-safe meta).
- **Error handling** — no central REST error middleware; convention is try/catch per controller → `logger.error` → `res.status(n).json({ message })`, with services throwing typed errors that carry `statusCode`.
- **The Postgres/Mongo migration** — `utils/dual-write.ts` (`shouldDualWrite`) and `config/read-switch.ts` (`isReadFromPostgres()`, gated on `READ_FROM_POSTGRES`) let services write both stores and read from either; many services exist in both `.service.ts` (Mongoose) and `.prisma.service.ts` forms. See [Data Layer](Data-Layer-and-Persistence) / [ADR-0001](ADR-0001-Postgres-Prisma).
- **Multi-tenant helpers** — `config/prisma.ts` re-exports schema-per-tenant helpers (`getTenantPrismaClient`, `registerTenant`, …) from `@yosemite-crew/database`; see [Multi-Tenancy and RBAC](Multi-Tenancy-and-RBAC).

## Directory map (`src/`)

```
app.ts, main.ts        entry / composition
routers/               one router per resource + index.ts registrar
controllers/           web/ (PMS) and app/ (mobile) controllers
services/              business logic (+ services/finance/, .prisma.service.ts variants)
models/                Mongoose models + role-permission.ts (RBAC vocabulary)
middlewares/           auth.ts, rbac.ts, validation.ts, upload.ts
config/                db, prisma, read-switch, stream-upload-policy
integrations/          adapter registry (IDEXX, Merck)
labs/                  lab-order adapter registry (IDEXX)
queues/ + workers/     BullMQ
utils/                 logger, dual-write, billing, scheduling, email, ...
```

## Related

- [Architecture Overview](Architecture-Overview) · [Data Layer](Data-Layer-and-Persistence) · [Multi-Tenancy and RBAC](Multi-Tenancy-and-RBAC) · [Backend Testing](Backend-Testing)
