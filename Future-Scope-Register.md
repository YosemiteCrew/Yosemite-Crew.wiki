# Future-Scope Register

A curated backlog of larger capabilities, filed as GitHub issues under the **`future-scope`** label so the direction is public and reviewable without committing a delivery date. The label description points here; the issues are canonical.

> "Future scope" means intentionally deferred, not rejected. Items graduate to the [Roadmap](Roadmap) when scoped and picked up.

## The register (#1648-#1670)

| # | Item | Area |
|---|------|------|
| [1670](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1670) | Universal Search | PMS / App / Backend - **partially shipped**: the web PIMS has a universal-search palette ([`UniversalSearchPalette.tsx`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/frontend/src/app/ui/layout/UniversalSearch/UniversalSearchPalette.tsx)) backed by scoped backend search routes ([`search.router.ts`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/backend/src/routers/search.router.ts)); the issue stays open for the full cross-surface scope |
| [1669](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1669) | Caching Strategy | Cloud / Backend |
| [1668](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1668) | Mailing Service Migration | Backend |
| [1667](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1667) | DICOM SR to HL7 / Imaging Interop | Backend / fhirtypes |
| [1666](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1666) | Data Portability | Cloud / Backend |
| [1665](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1665) | Offline-First Mobile | App / Backend |
| [1664](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1664) | Multi-Species Expansion | PMS / App / Backend |
| [1663](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1663) | AI-Native Clinical Discussion | PMS / Backend |
| [1662](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1662) | Voice-to-Text and Summarizer | PMS / Backend |
| [1661](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1661) | Veterinary Calculators and Charts | PMS / App / Backend — **partially shipped**: an 18-calculator library landed via PR [#1671](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1671) (merged 2026-07-03) and surfaces as a workspace `CalculatorsPanel` side modal via PR [#1977](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1977); charts remain |
| [1660](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1660) | AAHA / Inventory Codes and Controlled-Substance Enhancements | PMS / Backend |
| [1658](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1658) | Country Regulations and Compliance Packs | PMS / Backend |
| [1657](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1657) | Delete / Transfer Ownership | PMS / Superadmin / Backend |
| [1656](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1656) | Subscription Exhaustion UI | PMS / Backend |
| [1655](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1655) | Chat and Video | PMS / App / Backend |
| [1654](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1654) | Referrals | PMS / Backend - **partially shipped**: referral letters landed in the backend ([`referral-letter.service.ts`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/backend/src/services/referral-letter.service.ts) with controller/router); the issue stays open for the broader referral workflow |
| [1653](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1653) | Insurance | PMS / Backend |
| [1652](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1652) | Appointment Triaging / Smart Routing | PMS / Backend |
| [1651](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1651) | Waiting Room | PMS / Backend |
| [1650](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1650) | Triage Screen | PMS / Backend |
| [1649](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1649) | Apple Wallet / Google Wallet Companion Pass | App / Backend - **substantially shipped** as part of the pet-passport work ([`wallet-pass.service.ts`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/backend/src/services/wallet-pass.service.ts) covers both Apple and Google passes); the issue is still open |
| [1648](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1648) | Digital Pet Passport | PMS / App / Backend - **shipped**: PR [#1675](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1675) merged 2026-08-18, issue closed |

## Notable clusters

- **Interoperability & compliance:** imaging interop (#1667), country compliance packs (#1658), AAHA/controlled-substance (#1660) — see [FHIR and Interoperability](FHIR-and-Interoperability) / [Compliance](Compliance-and-Certifications).
- **AI-native clinical:** clinical discussion (#1663), voice-to-text/summarizer (#1662) — the "AI-native, not AI-bolted-on" direction.
- **Care operations:** triage (#1650/#1652), waiting room (#1651), referrals (#1654), insurance (#1653).
- **Platform:** caching (#1669), data portability (#1666), offline-first mobile (#1665), universal search (#1670).

## Related

- [Roadmap](Roadmap) · [Feature Backlog](Feature-Backlog) · [full `future-scope` label](https://github.com/YosemiteCrew/Yosemite-Crew/issues?q=is%3Aissue+label%3Afuture-scope)
