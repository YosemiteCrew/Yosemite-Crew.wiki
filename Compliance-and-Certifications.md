# Compliance and Certifications

Yosemite Crew handles veterinary health and financial data, so compliance is a first-class engineering concern rather than an afterthought. Yosemite Crew is a product of **DuneXploration UG (haftungsbeschränkt)**.

## Certifications and alignment

| Standard | Status | What it covers |
|----------|--------|----------------|
| **SOC 2 Type I** | Independent attestation report available; Type II in progress | Design of security controls at a point in time. |
| **ISO/IEC 27001:2022** | Aligned | Information security management system. |
| **GDPR** | Aligned | EU data protection — lawful basis, controller/processor roles, data-subject rights. |
| **BFSG / EAA (EU accessibility)** | In active remediation | European Accessibility Act / German BFSG obligations for the web app. |

## Data protection (GDPR)

- **Controller/processor split is explicit.** For developer-provisioned tenants, the platform is the **processor**; the developer (and the clinic whose data they hold) is the **controller** responsible for the lawful basis and for judging whether the hosting posture meets their obligations. This split is articulated in the proposed [ADR-0004](ADR-0004-Developer-Tenant-Data-Residency) (open PR [#1788](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1788), not yet merged).
- **Data residency is declared, not implied.** All hosted data currently lives in a single declared region, recorded on each tenant so multi-region is an additive change later. GDPR does not mandate EU-only storage; cross-border transfers rely on adequacy or SCCs where applicable. Self-hosting is the residency escape hatch.
- **Data portability** is a design goal — one-click full export, no fee, no notice period (see the [Future-Scope Register](Future-Scope-Register), #1666).

## Accessibility (BFSG / EAA / WCAG)

Accessibility is enforced, not aspirational:

- **Target:** WCAG **2.1 AA** as the floor, **2.2 AA** as the goal, driven by the EU Accessibility Act (EAA) and Germany's BFSG.
- **Enforced in CI:** jest-axe / axe-core assertions on every frontend component run inside the consolidated `ci.yaml` pipeline (the standalone `frontend-a11y` workflow was folded into it by PR [#1939](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1939)), with a Playwright smoke + a11y leg in `frontend-e2e.yml`; ARIA patterns are required for interactive elements, status, forms, tabs, dialogs, and tables.
- **Manual checks** that tooling can't automate — 200% zoom, reflow, reduced motion — have documented regression checklists.

The audit plan and checklists are in [Accessibility](Accessibility). A dedicated `/accessibility` statement page is part of the remediation.

## Clinical & controlled-substance compliance

- **Controlled-substance logging** is DEA-style append-only with regulatory export (AEMPS / RCVS / DEA formats configurable per country).
- **Country compliance packs** (region-specific audit exports, tax, controlled-substance rules) are a tracked roadmap item ([#1658](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1658)). See [FHIR and Interoperability](FHIR-and-Interoperability).

## Security reporting

Vulnerability reporting and the platform's security posture are covered in [Security](Security).

## Related

- [Security](Security) · [Accessibility](Accessibility) · [ADR-0004: Data residency](ADR-0004-Developer-Tenant-Data-Residency) · [Multi-Tenancy and RBAC](Multi-Tenancy-and-RBAC)
