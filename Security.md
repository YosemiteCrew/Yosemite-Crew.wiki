# Security

How to report a vulnerability, and how security is engineered into the platform.

## Reporting a vulnerability

> **Canonical source:** [SECURITY.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/SECURITY.md).

- Email **`security at yosemitecrew.com`** with a description and reproduction steps.
- You'll get a response **within one business day**.
- Please keep the issue confidential until users have had reasonable time to patch, and don't exploit it.
- There's no formal bug-bounty program yet (early-stage project), but reports are handled confidentially, contributors are credited if they wish, and Yosemite Crew commits not to pursue legal action for good-faith, non-exploitative research.

Do **not** open a public issue for a vulnerability — use the email process above.

## Security posture

Security is designed in at several layers, documented across this wiki:

- **No financial custody.** The platform is never the merchant of record and never holds clinic funds ([Payments Architecture](Payments-Architecture) / [ADR-0002](ADR-0002-Stripe-Direct-Charges)).
- **Provider-neutral auth** with self-hosted identity ([Authentication and Identity](Authentication-and-Identity) / [ADR-0003](ADR-0003-Auth-Boundary-SuperTokens)).
- **Org-scoped access control** — cross-tenant access is a bug class, not a feature ([Multi-Tenancy and RBAC](Multi-Tenancy-and-RBAC)).
- **AI agent least privilege** — the developer AI editing agent is draft-only, config-scoped, human-promoted, and designed assuming the model is compromised ([ADR-0005](ADR-0005-AI-Editing-Agent-Security)).
- **Data residency** posture is explicit and contractual ([ADR-0004](ADR-0004-Developer-Tenant-Data-Residency)).

## Secure development practices

- **Secrets never committed** — Secretlint + staged-secret scanner (and gitleaks if installed) on `pre-commit`; Gitleaks in CI. Rotate immediately on any suspected leak.
- **SAST + secrets via Aikido** before every push / PR ([Code Quality Gates](Code-Quality-Gates)).
- **CodeQL** and **dependency-review** run in CI ([CI/CD Pipeline](CICD-Pipeline)).
- Explicit validation at boundaries (Zod on the backend), secure defaults, least privilege.

## Active security work

- **Supply-chain security initiative** (SBOM, Dependabot, CI hardening): epic [#1721](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1721) — see [CI/CD Pipeline](CICD-Pipeline).
- IDOR / object-authorization fixes are handled as they're found (e.g. mobile task-detail access scoping).

**Completed:** the security-hardening workstream — cross-tenant authorization, RBAC scoping, and CI supply-chain ([#1796](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1796), remediating the automated-scan findings in [#1638](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1638)) — closed on 2026-07-14. Its successor, the 292-finding triage, landed in PR [#1860](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1860) (merged 2026-07-18), which hardened cross-tenant authorization and permission checks repo-wide: tenant scope is now derived from the resource being accessed.

## Compliance

SOC 2 Type 1, ISO 27001:2022, GDPR alignment, and EU accessibility obligations are covered in [Compliance and Certifications](Compliance-and-Certifications).

## Related

- [Compliance and Certifications](Compliance-and-Certifications) · [Code Quality Gates](Code-Quality-Gates) · [CI/CD Pipeline](CICD-Pipeline) · [Authentication and Identity](Authentication-and-Identity) · [Multi-Tenancy and RBAC](Multi-Tenancy-and-RBAC)
