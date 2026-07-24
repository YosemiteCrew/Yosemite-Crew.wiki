# Roadmap

Where the product is going, expressed as **Now / Next / Later** (plus a short **Recently shipped** ledger). The source of truth is [GitHub Issues](https://github.com/YosemiteCrew/Yosemite-Crew/issues) — this page is a curated view that links each item to its issue or epic. Longer-horizon ideas live in the [Future-Scope Register](Future-Scope-Register) and [Feature Backlog](Feature-Backlog).

> This is a snapshot; issue state on GitHub always wins. The [Wiki Style Guide](Wiki-Style-Guide) describes the quarterly re-sync that keeps this honest.

## Now (in flight)

| Workstream | Issue |
|-----------|-------|
| Developer portal phase 2 foundations (data API, MCP, SDK, ADRs) | [#1787](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1787) / PR [#1788](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1788) |
| Digital Pet Passport (companion ID + wallet passes) | [#1648](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1648) / PR [#1675](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1675) |
| ActivityPub federation for self-hosted + cloud instances | [#1694](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1694) / PR [#1762](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1762) |
| Fix the flaky mobile Jest suite | [#1822](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1822) |
| PIMS QA bug backlog (clinic-reported bugs on the shipped warm-bone UI) | [#1879-#1911](https://github.com/YosemiteCrew/Yosemite-Crew/issues?q=is%3Aissue+is%3Aopen+label%3Abug) |

## Recently shipped

| Workstream | Landed |
|-----------|--------|
| SuperTokens auth boundary + migration | PR [#1763](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1763), merged 2026-07-16; epic [#1672](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1672) stays open for follow-ups |
| Retire the MongoDB migration scaffold (Postgres is sole system of record) | PR [#1819](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1819), merged 2026-07-18; [#1818](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1818) stays open for follow-ups |
| Security hardening: cross-tenant authz, RBAC scoping (292-finding sweep, superseding [#1796](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1796)) | PR [#1860](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1860), merged 2026-07-18 |
| Warm-bone UI overhaul - web PIMS | PR [#1799](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1799) (2026-07-17), responsive rebuild PR [#1912](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1912) (07-19), 1:1 design pass PR [#1916](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1916) (07-20); epic [#1798](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1798) closed 2026-07-24 |
| Warm-bone UI overhaul - mobile | foundation PR [#1792](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1792), merged 2026-07-20; epic [#1791](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1791) closed 2026-07-24 |
| Rebuild the public marketing site (warm-bone) | PR [#1773](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1773), merged 2026-07-18; epic [#1772](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1772) closed 2026-07-24 |
| Contributor context across Markdown docs | PR [#1771](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1771), merged 2026-07-14 ([#1770](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1770) closed) |
| Desktop SonarCloud maintainability | PR [#1817](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1817), merged 2026-07-09 ([#1816](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1816) closed) |
| Mobile test coverage to 95%+ | [#1794](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1794) closed |
| PIMS chat restyle + org-scoped conversations | PRs [#1874](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1874) (2026-07-18) and [#1975](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1975) (2026-07-22); [#1674](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1674) closed |

## Next (planned / scoped)

| Workstream | Issue |
|-----------|-------|
| Payment-gateway abstraction: Stripe + CareCredit / Scratchpay | [#1659](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1659) |
| Developer portal: sign-in + customize your own PIMS | [#1582](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1582) |
| Developer portal: API keys and metered billing | [#1695](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1695) |
| Supply Chain Security Initiative (epic) | [#1721](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1721) |
| SBOM generation with Syft | [#1722](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1722) |
| `notifications` for web PMS | [#1471](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1471) |
| Pet-parent MCP connector | [#1588](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1588) |
| Automate status-page incidents (OpenStatus webhook) | [#1608](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1608) |

Many of these have a design brief in [Design Docs & Plans](Plans-Index).

## Later

The long-horizon backlog is tracked in two places:

- **[Future-Scope Register](Future-Scope-Register)** — the labeled `future-scope` items (#1648-#1670): universal search, caching, offline-first mobile, multi-species, AI-native clinical discussion, imaging interop, and more.
- **[Feature Backlog](Feature-Backlog)** — older feature ideas (wellness, knowledge library, vaccination management, and others).

## Related

- [Plans Index](Plans-Index) · [Future-Scope Register](Future-Scope-Register) · [Feature Backlog](Feature-Backlog) · [ADR Index](ADR-Index)
