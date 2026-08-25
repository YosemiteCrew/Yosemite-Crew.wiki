# Roadmap

Where the product is going, expressed as **Now / Next / Later** (plus a short **Recently shipped** ledger). The source of truth is [GitHub Issues](https://github.com/YosemiteCrew/Yosemite-Crew/issues) — this page is a curated view that links each item to its issue or epic. Longer-horizon ideas live in the [Future-Scope Register](Future-Scope-Register) and [Feature Backlog](Feature-Backlog).

> This is a snapshot; issue state on GitHub always wins. The [Wiki Style Guide](Wiki-Style-Guide) describes the quarterly re-sync that keeps this honest.

> **Maintenance note (2026-08-25):** the public [roadmap board](https://github.com/orgs/YosemiteCrew/projects/6) is now auto-reconciled from the issue tracker by the [`roadmap.yml` workflow](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/.github/workflows/roadmap.yml) (on every issue event, plus daily). This page therefore tracks **themes at a coarse grain**, not per-issue status - for live status, use the board or the tracker.

## Now (in flight)

| Workstream | Issue |
|-----------|-------|
| Developer portal phase 2 foundations (data API, MCP, SDK, ADRs) | [#1787](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1787) / PR [#1788](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1788) |
| QA bug backlog (clinic-reported bugs across PIMS, mobile, and the public site) | [open `bug`-labeled issues](https://github.com/YosemiteCrew/Yosemite-Crew/issues?q=is%3Aissue+is%3Aopen+label%3Abug) |

## Recently shipped (last month, coarse grain)

| Workstream | Landed |
|-----------|--------|
| ActivityPub federation for self-hosted + cloud instances | PR [#1762](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1762), merged 2026-08-22; [#1694](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1694) stays open for follow-ups |
| Digital Pet Passport: companion ID, verifiable share, Apple/Google Wallet passes | PR [#1675](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1675), merged 2026-08-18; [#1648](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1648) closed |
| VeNom clinical vocabulary: hierarchy import + Spanish/Portuguese translations | PRs [#2460](https://github.com/YosemiteCrew/Yosemite-Crew/pull/2460), [#2468](https://github.com/YosemiteCrew/Yosemite-Crew/pull/2468), [#2479](https://github.com/YosemiteCrew/Yosemite-Crew/pull/2479), merged 2026-08-24 |
| Backend authorization hardening sweep (identity + tenant scope bound to verified session state) | PR [#2392](https://github.com/YosemiteCrew/Yosemite-Crew/pull/2392), merged 2026-08-22 |
| Supply-chain security: SBOM, vulnerability and license gates | PR [#2095](https://github.com/YosemiteCrew/Yosemite-Crew/pull/2095), merged 2026-08-09; epic [#1721](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1721) and [#1722](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1722) closed |
| CI-driven API deploys | PR [#2433](https://github.com/YosemiteCrew/Yosemite-Crew/pull/2433), merged 2026-08-23 |
| Branch-integrity guards (promotion guard + automatic back-merge) | PRs [#2143](https://github.com/YosemiteCrew/Yosemite-Crew/pull/2143) (2026-08-13) and [#2481](https://github.com/YosemiteCrew/Yosemite-Crew/pull/2481) (2026-08-24) |
| TLS certificate expiry monitoring | PR [#2139](https://github.com/YosemiteCrew/Yosemite-Crew/pull/2139), merged 2026-08-13 |
| Estimate-to-invoice conversion | PR [#2429](https://github.com/YosemiteCrew/Yosemite-Crew/pull/2429), merged 2026-08-24 |
| Care-reminder email opt-out and unsubscribe | PR [#2419](https://github.com/YosemiteCrew/Yosemite-Crew/pull/2419), merged 2026-08-23 |

Earlier shipped work (the SuperTokens migration, the MongoDB scaffold retirement, the warm-bone UI overhauls, the marketing-site rebuild) has rolled off this ledger; it remains visible in [closed issues](https://github.com/YosemiteCrew/Yosemite-Crew/issues?q=is%3Aissue+is%3Aclosed) and the [roadmap board](https://github.com/orgs/YosemiteCrew/projects/6).

## Next (planned / scoped)

| Workstream | Issue |
|-----------|-------|
| Payment-gateway abstraction: Stripe + CareCredit / Scratchpay | [#1659](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1659) |
| Developer portal: sign-in + customize your own PIMS | [#1582](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1582) |
| Developer portal: API keys and metered billing | [#1695](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1695) |
| `notifications` for web PMS | [#1471](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1471) |
| Pet-parent MCP connector | [#1588](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1588) |
| Automate status-page incidents (OpenStatus webhook) | [#1608](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1608) |

Many of these have a design brief in [Design Docs & Plans](Plans-Index).

## Later

The long-horizon backlog is tracked in two places:

- **[Future-Scope Register](Future-Scope-Register)** - the labeled `future-scope` items (#1648-#1670): caching, offline-first mobile, multi-species, AI-native clinical discussion, imaging interop, and more. Several (pet passport, wallet passes, universal search, referrals) have since fully or partially shipped - the register tracks that status.
- **[Feature Backlog](Feature-Backlog)** - older feature ideas; most of the legacy pet-owner items were closed as not-planned in a 2026-07 tracker cleanup, and a few platform items remain open.

## Related

- [Plans Index](Plans-Index) · [Future-Scope Register](Future-Scope-Register) · [Feature Backlog](Feature-Backlog) · [ADR Index](ADR-Index)
