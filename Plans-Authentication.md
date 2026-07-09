# Plans: Authentication

Moving auth off external providers and hardening web sign-in. Architecture context: [Authentication and Identity](Authentication-and-Identity) and [ADR-0003](ADR-0003-Auth-Boundary-SuperTokens).

## SuperTokens migration

> **Canonical source:** [`supertokens-migration.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/supertokens-migration.md)
> **Status:** in progress — epic [#1672](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1672), PR [#1763](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1763).

Replace AWS Cognito (email/OTP) and Firebase (social) with self-hosted **SuperTokens** in `apps/mobileAppYC` and `apps/backend`, behind a **feature flag with a dual-verify period** (accept old and new tokens during cutover). The migration establishes a provider-neutral auth boundary — `requireWebAuth` supersedes `authorizeCognito` — so the provider becomes a swappable adapter. The seven-role RBAC model is preserved. Decision record: [ADR-0003](ADR-0003-Auth-Boundary-SuperTokens).

## Passkeys, MFA / 2FA (web PIMS)

> **Canonical source:** [`pms-web-passkey-mfa-2fa-implementation-guide.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/pms-web-passkey-mfa-2fa-implementation-guide.md)

A Postgres-first plan to add:

- **Apple / WebAuthn passkey sign-in** for the web PIMS,
- **MFA / 2FA** for password logins,
- and broader auth hardening and observability across `apps/frontend` + `apps/backend`.

Designed to layer on top of the provider-neutral boundary above rather than being wired to a specific vendor.

## Related

- [Authentication and Identity](Authentication-and-Identity) · [ADR-0003](ADR-0003-Auth-Boundary-SuperTokens) · [Multi-Tenancy and RBAC](Multi-Tenancy-and-RBAC) · [Security](Security)
