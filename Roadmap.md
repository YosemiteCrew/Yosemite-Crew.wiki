# Roadmap

Where the product is going, expressed as **Now / Next / Later**. The source of truth is [GitHub Issues](https://github.com/YosemiteCrew/Yosemite-Crew/issues) — this page is a curated view that links each item to its issue or epic. Longer-horizon ideas live in the [Future-Scope Register](Future-Scope-Register) and [Feature Backlog](Feature-Backlog).

> This is a snapshot; issue state on GitHub always wins. The [Wiki Style Guide](Wiki-Style-Guide) describes the quarterly re-sync that keeps this honest.

## Now (in flight)

| Workstream | Issue |
|-----------|-------|
| Retire the MongoDB migration scaffold (Postgres is sole datastore) | [#1818](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1818) |
| SuperTokens auth boundary + migration (epic) | [#1672](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1672) / PR [#1763](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1763) |
| Developer portal phase 2 foundations (data API, MCP, SDK, ADRs) | [#1787](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1787) / PR [#1788](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1788) |
| Security hardening: cross-tenant authz, RBAC scoping, CI supply-chain | [#1796](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1796) |
| Warm-bone UI overhaul - web PIMS | [#1798](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1798) |
| Warm-bone UI overhaul - mobile | [#1791](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1791) |
| Rebuild the public marketing site (warm-bone) | [#1772](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1772) |
| Contributor context across Markdown docs | [#1770](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1770) |
| Desktop SonarCloud maintainability | [#1816](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1816) |
| Mobile test coverage to 95%+ | [#1794](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1794) |
| Fix the flaky mobile Jest suite | [#1822](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1822) |
| Digital Pet Passport (companion ID + wallet passes) | [#1648](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1648) |

## Next (planned / scoped)

| Workstream | Issue |
|-----------|-------|
| Payment-gateway abstraction: Stripe + CareCredit / Scratchpay | [#1659](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1659) |
| Developer portal: sign-in + customize your own PIMS | [#1582](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1582) |
| Developer portal: API keys and metered billing | [#1695](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1695) |
| Improve PIMS chat UI + colleague messaging across the network | [#1674](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1674) |
| Supply Chain Security Initiative (epic) | [#1721](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1721) |
| SBOM generation with Syft | [#1722](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1722) |
| `notifications` for web PMS | [#1471](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1471) |
| Pet-parent MCP connector | [#1588](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1588) |
| Automate status-page incidents (OpenStatus webhook) | [#1608](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1608) |
| ActivityPub federation for self-hosted + cloud instances | [#1694](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1694) |

Many of these have a design brief in [Design Docs & Plans](Plans-Index).

## Later

The long-horizon backlog is tracked in two places:

- **[Future-Scope Register](Future-Scope-Register)** — the labeled `future-scope` items (#1648-#1670): universal search, caching, offline-first mobile, multi-species, AI-native clinical discussion, imaging interop, and more.
- **[Feature Backlog](Feature-Backlog)** — older feature ideas (wellness, knowledge library, vaccination management, and others).

## Related

- [Plans Index](Plans-Index) · [Future-Scope Register](Future-Scope-Register) · [Feature Backlog](Feature-Backlog) · [ADR Index](ADR-Index)
