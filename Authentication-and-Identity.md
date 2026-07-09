# Authentication and Identity

How users prove who they are, and the migration moving auth off external providers. The **decision** is [ADR-0003](ADR-0003-Auth-Boundary-SuperTokens); the full rollout plan is [Plans - Authentication](Plans-Authentication).

## Current state

Authentication is split across two external identity providers:

- **Web (PIMS):** AWS **Cognito** — email / OTP, JWT verified against Cognito's JWKS. Backend middleware historically named the provider directly (`authorizeCognito`).
- **Mobile (pet owners):** **Firebase** — social sign-in, plus a custom mobile auth path (`AuthUserMobile`).
- **Realtime:** the Socket.IO handshake verifies the same Cognito JWT, so websockets add no new auth surface ([Realtime](Realtime-and-Notifications)).

## Target: a provider-neutral boundary with SuperTokens

[ADR-0003](ADR-0003-Auth-Boundary-SuperTokens) introduces a **provider-neutral authentication boundary** and makes self-hosted **SuperTokens** the first adapter behind it:

- Route protection stops naming a vendor — `requireWebAuth` supersedes `authorizeCognito`.
- Email/OTP (Cognito) and social (Firebase) sign-in migrate onto self-hosted SuperTokens in `apps/backend` and `apps/mobileAppYC`, rolled out **behind a feature flag with a dual-verify window** rather than a hard switch.
- The SuperTokens deployment sits in the **same declared region** as tenant data, giving identity and tenant data one residency posture ([ADR-0004](ADR-0004-Developer-Tenant-Data-Residency)).

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Backend (requireWebAuth)
    participant NEW as SuperTokens
    participant OLD as Cognito / Firebase
    Note over API: dual-verify window (feature-flagged)
    C->>API: request with token
    API->>NEW: verify (new provider)
    alt valid on SuperTokens
        NEW-->>API: ok
    else not yet migrated
        API->>OLD: verify (legacy)
        OLD-->>API: ok
    end
    API-->>C: authorized (org-scoped)
```

Tracked as epic [#1672](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1672) / PR [#1763](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1763). Roadmap items on top of the migration — **passkeys (WebAuthn) and MFA/2FA** for the web PIMS — are captured in [Plans - Authentication](Plans-Authentication).

## Authorization: org context + RBAC

Authentication answers "who are you"; **authorization** answers "what can you do here", and it is always **organization-scoped**. The session carries an org context claim:

```ts
interface OrgSessionClaim {
  orgId: string;
  role: 'OWNER' | 'ADMIN' | 'SUPERVISOR' | 'VETERINARIAN'
      | 'TECHNICIAN' | 'ASSISTANT' | 'RECEPTIONIST';
  permissions: string[]; // e.g. ['appointments:view:any', 'prescription:write']
}
```

The seven-role model and its fine-grained permission strings are documented in [Multi-Tenancy and RBAC](Multi-Tenancy-and-RBAC). This role structure is preserved across the SuperTokens migration.

## Developer platform identity

External developers authenticate differently from clinic staff — via **`DeveloperApiKey`** (hashed keys, scoped) enforced by `authorizeApiKey` + `requireScope`, with usage metering and per-key rate limits. Publishing/promoting config still requires an interactive human web session (`requireWebAuth`). See [Developer Portal](Developer-Portal), [ADR-0004](ADR-0004-Developer-Tenant-Data-Residency), and [ADR-0005](ADR-0005-AI-Editing-Agent-Security).

## SuperAdmin

The separate [SuperAdmin](SuperAdmin) app uses **SuperTokens exclusively** (EmailPassword, EmailVerification, Session, UserMetadata, UserRoles, TOTP/MFA) with no dedicated database — even its audit log lives in UserMetadata ([SuperAdmin ADR-0001](SuperAdmin-ADR-0001-Audit-Log)).

## Related

- [ADR-0003: Auth boundary / SuperTokens](ADR-0003-Auth-Boundary-SuperTokens) · [Plans - Authentication](Plans-Authentication) · [Multi-Tenancy and RBAC](Multi-Tenancy-and-RBAC) · [Security](Security)
