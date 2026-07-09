# Design Docs & Plans

Engineering plans and implementation guides live in [`docs/plans/`](https://github.com/YosemiteCrew/Yosemite-Crew/tree/main/docs/plans) in the repo — each is the design brief for a feature or workstream. This section groups them by theme, summarizes each, and tracks status. **The repo file is canonical**; these pages exist so you can browse the plans without cloning.

> There is also a broad, living **[PIMS architecture guide](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/guide/pims-architecture.md)** (`docs/guide/pims-architecture.md`) that is the source of truth for new module design across the clinical workflow (appointments, SOAP, vitals, prescriptions, treatment plans, inventory, finance, discharge, and more). The plans below are the deeper, per-workstream briefs.

## Plans by theme

| Theme | What it covers |
|-------|----------------|
| **[Payments and Currency](Plans-Payments-and-Currency)** | Multi-currency (EUR/USD/GBP) across backend, web, mobile; invoice linking for mobile-booked appointments. |
| **[Authentication](Plans-Authentication)** | SuperTokens migration ([ADR-0003](ADR-0003-Auth-Boundary-SuperTokens)); passkeys, MFA/2FA for the web PIMS. |
| **[Support Chat](Plans-Support-Chat)** | A Stream-based support channel connecting PMS/mobile users to Superadmin support. |
| **[Companion and Clinical History](Plans-Companion-and-Clinical-History)** | A unified, org-scoped medical-history timeline (backend + frontend). |
| **[Clinical Terms / SOAP](Plans-Clinical-Terms-SOAP)** | Inline clinical-term autocomplete in the SOAP form. |
| **[PMS Documents](Plans-PMS-Documents)** | Carry newly captured document metadata through the create path. |
| **[Mobile App Update](Plans-Mobile-App-Update)** | Remote force/optional app-update policy. |
| **[Super Admin](Plans-Super-Admin)** | A production-grade multi-tenant governance/admin app. |
| **[Frontend Convergence](Plans-Frontend-Convergence)** | Normalize the design system and converge web/mobile tokens. |

## How these relate to the roadmap

Plans are the **how**; the [Roadmap](Roadmap) is the **when/what**. Many plans map directly to an active workstream or epic (e.g. the SuperTokens plan ↔ epic [#1672](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1672), payments ↔ [#1659](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1659)). Developer-platform designs (data API, MCP server, AI agent, website builder) are captured under [Developer Portal](Developer-Portal) and ADRs [0004](ADR-0004-Developer-Tenant-Data-Residency)/[0005](ADR-0005-AI-Editing-Agent-Security).

## Related

- [Roadmap](Roadmap) · [ADR Index](ADR-Index) · [Architecture Overview](Architecture-Overview)
