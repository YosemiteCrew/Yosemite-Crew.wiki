# SuperAdmin

[SuperAdmin](https://github.com/YosemiteCrew/SuperAdmin) is an **internal governance/admin panel** in a **separate repository**. Its defining trait: it uses **SuperTokens for everything** and has **no database** — even the audit log lives in auth metadata. Canonical code: `apps/admin` in the SuperAdmin repo. Its own decision log: [SuperAdmin ADR-0001](SuperAdmin-ADR-0001-Audit-Log).

## Framework

Next.js 15 (App Router, Turbopack dev), React 19, TypeScript strict, Tailwind 4, Jest + Testing Library + `jest-axe`. **No client state library** — local React state, Server Components, and URL params. App shell under `src/app/` (`layout.tsx`, route group `(routes)/(dashboard)/…`, auth catch-all `app/auth/[[...path]]/page.tsx`, API routes under `app/api/`, and a SuperTokens provider component).

## Auth — SuperTokens (mandatory MFA)

`src/app/config/backend.ts` (`backendConfig()`) initializes the recipes and the authorization gate:

- **EmailPassword** with **public self-registration disabled** (`signUpPOST: undefined` — closes a bootstrap-email takeover vector); sign-in blocks disabled accounts; `signInPOST` writes `lastSignInAt` to UserMetadata.
- **EmailVerification** (`OPTIONAL`), **Session**, **UserMetadata**, **UserRoles**.
- **TOTP + MultiFactorAuth** overriding `getMFARequirementsForAuth` to **always require TOTP** — MFA is mandatory.
- `requireSuperAdmin()` is the per-request gate: authenticated session → `assertSuperAdmin` (role `superadmin`, tenant `public`, with a `superadminBootstrapEmails` bootstrap path) → MFA-complete check (redirect to `/auth/mfa/totp`) → disabled-account check. `isUserDisabled` fails **closed** on sign-in.

## Feature areas (`src/app/features/`)

- **`audit/`** — the audit log (see below): `store.ts`, `audit.ts`, `types.ts`, `filter.ts`, `csv.ts`, `AuditTable.tsx`, `AuditTimeline.tsx`.
- **`users/`** — user management: `UsersTable`, `UserRowActions`, delete/disable/verify-email/reset-MFA/role actions, CSV export, per-user `[id]/` pages and `SessionsSection`.
- **`organizations/`** — org verification/corroboration/demo handling: `CorroborationPanel`, `OrganizationRowActions`, verification logic.
- **`settings/`** — profile + change-email forms.
- **`analytics/`** and **`auth/`** — dashboard analytics and auth barrels.

## The audit log (no database)

The audit trail is a single append-only record in **SuperTokens UserMetadata** under a reserved id `superadmin:audit-log`, key `events` (`src/app/features/audit/store.ts`). `recordAuditEvent()` prepends via `prependCapped` (cap 250) and writes back; it's **best-effort and non-blocking** — failures are caught so a failed audit write never blocks the privileged action it records. `AuditAction` covers user delete/disable/enable/email/MFA/session events, role grant/revoke, and org verify/suspend/reactivate. Full decision, including the accepted trade-offs (no compare-and-swap, advisory-not-authoritative, 250-cap): [SuperAdmin ADR-0001](SuperAdmin-ADR-0001-Audit-Log).

```mermaid
flowchart LR
    ACT["Admin action<br/>(disable user, change role...)"] --> REC["recordAuditEvent()"]
    REC -->|read-modify-write| UM["SuperTokens UserMetadata<br/>id: superadmin:audit-log"]
    UM --> CAP["prependCapped (max 250)"]
    REC -. "best-effort: errors swallowed,<br/>never blocks the action" .-> ACT
```

## No database

Confirmed: **zero** database dependencies — no prisma/mongoose/pg anywhere. Runtime deps are only `next`, `react`, `clsx`, `react-icons`, and the SuperTokens packages. All persistence (users, sessions, roles, disabled flags, last-sign-in, and the audit log) lives in the SuperTokens core via UserMetadata/UserRoles. This is what [SuperAdmin ADR-0001](SuperAdmin-ADR-0001-Audit-Log) documents.

## Governance & plans

SuperAdmin follows Yosemite-Crew governance but scopes with its own list. The production-grade blueprint is [Plans: Super Admin](Plans-Super-Admin); the support-queue design is in [Plans: Support Chat](Plans-Support-Chat).

## Related

- [SuperAdmin ADR-0001: Audit Log](SuperAdmin-ADR-0001-Audit-Log) · [Plans: Super Admin](Plans-Super-Admin) · [Authentication and Identity](Authentication-and-Identity) · [Architecture Overview](Architecture-Overview)
