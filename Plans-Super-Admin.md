# Plans: Super Admin

> **Canonical source:** [`super-admin-production-grade-plan.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/super-admin-production-grade-plan.md)

A plan for a production-grade, multi-tenant **governance/admin** application (react-admin based). **This plan is a historical design document, superseded by the shipped implementation** - it is kept mirrored here for the reasoning it records, not as a description of the current app.

## What it covers

- **Multi-tenant governance** with tenant financials **hidden** by default.
- **Audited, time-limited break-glass access** — privileged access is logged and expires.
- **Cognito + MFA** for admin auth, with strict **zero-error CI**.

> **How the shipped app diverged:** the live [SuperAdmin](https://github.com/YosemiteCrew/SuperAdmin) app is a separate repository built on **Next.js + SuperTokens** (not react-admin + Cognito). On that repo's `main` it now carries its own **Prisma-backed Postgres** (`packages/database/prisma`, with migrations for a consent ledger, contact leads, and data requests) alongside the SuperTokens-side audit log ([SuperAdmin ADR-0001](SuperAdmin-ADR-0001-Audit-Log)), and it deploys via **AWS Amplify** (`amplify.yml`, [`docs/deploy.md`](https://github.com/YosemiteCrew/SuperAdmin/blob/main/docs/deploy.md)). See [SuperAdmin](SuperAdmin) for the current app.

## Related

- [SuperAdmin](SuperAdmin) · [SuperAdmin ADR-0001: Audit Log](SuperAdmin-ADR-0001-Audit-Log) · [Plans: Support Chat](Plans-Support-Chat)
