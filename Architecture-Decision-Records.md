# Architecture Decision Records

An ADR captures one architectural decision: the context that forced it, what was decided, and the trade-offs accepted. It exists so a new contributor can understand *why* the code looks the way it does without reverse-engineering it from git blame. The full process (when to write one, numbering, status lifecycle) lives in [docs/adr/README.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/adr/README.md) in the main repo — that's the canonical source; this page is an index for browsability.

## Yosemite-Crew (this repo)

| # | Title | Status |
|---|-------|--------|
| [0001](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/adr/0001-postgres-prisma-source-of-truth.md) | Postgres + Prisma as the target source of truth | Accepted (migration in progress) |
| [0002](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/adr/0002-stripe-direct-charges-merchant-of-record.md) | Stripe Standard Connect with direct charges; clinic as merchant of record | Accepted |

## SuperAdmin (separate repo)

SuperAdmin ([github.com/YosemiteCrew/SuperAdmin](https://github.com/YosemiteCrew/SuperAdmin)) keeps its own ADR log next to its own code:

| # | Title | Status |
|---|-------|--------|
| [0001](https://github.com/YosemiteCrew/SuperAdmin/blob/main/docs/adr/0001-audit-log-on-supertokens-usermetadata.md) | Audit log persisted in SuperTokens UserMetadata (no dedicated DB, no CAS) | Accepted |

## Writing a new ADR

Contributors: open a PR against `docs/adr/` in the repo the decision belongs to (not this wiki), using the template linked from that repo's ADR index. This page gets updated alongside the PR that adds the ADR.
