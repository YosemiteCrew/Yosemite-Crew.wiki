# Plans: Super Admin

> **Canonical source:** [`super-admin-production-grade-plan.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/super-admin-production-grade-plan.md)

A plan for a production-grade, multi-tenant **governance/admin** application (react-admin based).

## What it covers

- **Multi-tenant governance** with tenant financials **hidden** by default.
- **Audited, time-limited break-glass access** — privileged access is logged and expires.
- **Cognito + MFA** for admin auth, with strict **zero-error CI**.

> The live [SuperAdmin](https://github.com/YosemiteCrew/SuperAdmin) app is a separate repository and has evolved its own decisions — notably auth-only persistence with the audit log in SuperTokens UserMetadata ([SuperAdmin ADR-0001](SuperAdmin-ADR-0001-Audit-Log)). This plan is the original production-grade blueprint; see [SuperAdmin](SuperAdmin) for the current app.

## Related

- [SuperAdmin](SuperAdmin) · [SuperAdmin ADR-0001: Audit Log](SuperAdmin-ADR-0001-Audit-Log) · [Plans: Support Chat](Plans-Support-Chat)
