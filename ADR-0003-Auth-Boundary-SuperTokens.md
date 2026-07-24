# ADR-0003. Provider-neutral auth boundary with SuperTokens as the first adapter

> **Provisional page.** The canonical ADR file has not yet landed on `main` — it ships with PR [#1763](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1763) (epic [#1672](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1672)). This page summarizes the decision as referenced by [ADR-0004](ADR-0004-Developer-Tenant-Data-Residency) and [ADR-0005](ADR-0005-AI-Editing-Agent-Security) and the [SuperTokens migration plan](Plans-Authentication); once the ADR file merges, this page becomes a mirror of it.

**Status:** Accepted (PR #1763, merged 2026-07-16)
**Date:** 2026-07-02

## Context

Authentication was split across two external identity providers: **AWS Cognito** (email / OTP sign-in) and **Firebase** (social sign-in), with provider specifics wired directly into backend middleware (`authorizeCognito`) and the mobile and web clients. That coupling made the auth provider expensive to change, spread provider-specific assumptions across the codebase, and left auth data residency tied to a provider's region rather than the platform's.

The developer platform (epic [#1582](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1582)) and its data-residency decision ([ADR-0004](ADR-0004-Developer-Tenant-Data-Residency)) both need one consistent answer to "where does identity live and how is it verified", independent of any single vendor.

## Decision

Introduce a **provider-neutral authentication boundary** and make **self-hosted SuperTokens** the first adapter behind it:

- Replace the Cognito-specific middleware with a provider-neutral guard — `requireWebAuth` supersedes `authorizeCognito` — so route protection no longer names a vendor. Downstream work (e.g. PR [#1696](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1696)) renames call sites to the neutral guard now that this has landed.
- Migrate email/OTP (Cognito) and social (Firebase) sign-in onto self-hosted SuperTokens in `apps/backend` and `apps/mobileAppYC`, rolled out **behind a feature flag with a dual-verify period** (accept tokens from the old and new systems during cutover) rather than a hard switch.
- The SuperTokens deployment sits in the **same declared region** as tenant data, so identity and tenant data share one residency posture ([ADR-0004](ADR-0004-Developer-Tenant-Data-Residency)).

## Consequences

**Good:**
- Auth provider becomes a swappable implementation detail rather than a cross-cutting dependency; the platform owns its identity store.
- One residency answer for identity and tenant data.
- A neutral guard (`requireWebAuth`) that the rest of the codebase — including the developer platform's `requireScope`/`authorizeApiKey` layers — composes against.

**Bad / accepted trade-offs:**
- Self-hosting SuperTokens adds an operational component to run, back up, and monitor.
- The dual-verify window means two verification paths are live during cutover.
- Every `authorizeCognito` call site must be renamed to `requireWebAuth`, a cross-file change coordinated with in-flight PRs.

## Related

- Full migration plan: [Plans - Authentication](Plans-Authentication)
- Current state: [Authentication and Identity](Authentication-and-Identity)
- Epic: [#1672](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1672) · PR: [#1763](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1763)
