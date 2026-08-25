# CI/CD Pipeline

What runs on a PR and how each app deploys. The workflow files in [`.github/workflows/`](https://github.com/YosemiteCrew/Yosemite-Crew/tree/main/.github/workflows) are canonical — this page is the map.

## Continuous integration (on PRs)

A representative set of the checks that gate a PR (see the workflows directory for the current, exact list - ~27 workflow files as of 2026-08):

| Workflow | Purpose | Gates |
|----------|---------|-------|
| `CI` (`ci.yaml`) | The single-run pipeline (PR [#1939](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1939), merged 2026-07-20): one orchestrator calling reusable stages in the same run - `_core.yaml` (detect affected workspaces, build shared artifacts once, lint/type-check), `_test.yaml` (sharded Jest suites with per-app coverage floors; includes the jest-axe a11y specs), `_migration.yaml` (Prisma migrations applied to a real Postgres + schema/drift validation), `_sonar.yaml` (scan-only SonarCloud consuming the test stage's coverage; **skips Dependabot PRs**), and `frontend-quality.yml` (bundle budgets + Lighthouse). Also runs a `mobile-version` preflight (`scripts/mobile/version.mjs --check`) and a `ci-required` roll-up job that aggregates every stage - published but **not yet a required status check**; the switchover runbook is [`docs/ci/required-checks-migration.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/ci/required-checks-migration.md) | all PRs, pushes to `main`/`dev`, merge queue, dispatch |
| `sonar-cloud-analysis` | Nightly full type-aware SonarCloud analysis (schedule + dispatch); PR/push Sonar runs as the scan-only `_sonar` stage inside `CI` — see [Code Quality Gates](Code-Quality-Gates) | nightly cron + manual dispatch (no longer runs on PRs) |
| `frontend-quality` | Reusable bundle-budget + Lighthouse stage, `workflow_call`-only — invoked from `ci.yaml`, not triggered on its own | via `CI` |
| `frontend-e2e` | Playwright E2E | frontend-path PRs (public smoke + a11y only; the credentialed auth suite is dispatch-only behind the `e2e` environment after [#1869](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1869)) |
| `desktop-e2e` | Playwright-Electron E2E suite (`apps/desktop/tests/e2e`) | PRs + pushes to `main`/`dev` |
| `react-doctor` | React diagnostics; posts a sticky summary comment on the PR | PRs |
| `chromatic` | Visual regression (Storybook) | frontend changes |
| `codeql` | CodeQL security analysis | push (`main`/`dev`) + PRs + weekly schedule (push trigger restored by [#1937](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1937)) |
| `dependency-review` | Dependency vulnerability scan | all PRs |
| `secret-scan` | Gitleaks secret detection | all PRs |
| `pr-governance` | PR-title / conventional-commit gate | all PRs |
| `supply-chain` | SBOM generation (Syft, digest-pinned) + supply-chain gates - see below | PRs, merge queue, pushes to `main`/`dev`, tag pushes |
| `promotion-guard` | Enforces that only `dev` may merge into `main` (bot PRs auto-retargeted at `dev`; human override via the `main-direct` label) | PRs targeting `main` |
| `back-merge` | Opens a back-merge PR into `dev` on every push to `main`, so `dev` always contains `main` | pushes to `main` |

Beyond the PR gates, scheduled/operational workflows include `tls-expiry.yml` (daily certificate-expiry check), `roadmap.yml` (issue-driven roadmap board sync), `repo-stats.yml` (nightly stats), `release-notes.yml` and `desktop-release.yml`/`mobile-release.yml` (see below), and `deploy-api.yml` (manual API deploys - see [Release Process](Release-Process)).

> The former `ci-affected`, `frontend-a11y`, and `dev-docs-build` workflows were deleted in PR #1939 — their jobs now run as stages of `ci.yaml` (jest-axe a11y specs run as ordinary frontend Jest specs inside the `_test` shards).

> The PR-title gate **requires a scope** — a scopeless title passes local commitlint but reds the PR. See [Contributing and Governance](Contributing-and-Governance).

CI is configured to **cancel in-progress runs** when a branch is pushed again. A **CONFLICTING/DIRTY** PR silently skips `pull_request`-triggered Actions (only always-on scanners like GitGuardian/Aikido run) — check `mergeStateStatus`, merge `dev`, reinstall, and push before relying on CI.

## Continuous deployment

Deployment is per-app and not unified — full detail in [Release Process](Release-Process):

- **Frontend / PIMS (web):** continuously deployed on every push to `main`/`dev` touching frontend paths (`cd-frontend.yaml`); `pims-v*` tags label release points.
- **Backend API:** deployed via `deploy-api.yml` - manual `workflow_dispatch` with a `dev`/`production` environment choice, concurrency-locked per host. Deploys are a decision, not a side effect of merging; deploy the API before promoting `dev` into `main`.
- **Desktop:** a semver `v*` tag on `main` (NOT `desktop-v*` - electron-updater drops non-semver tags) triggers `desktop-release.yml`, which verifies the tag matches `apps/desktop/package.json` (a `verify` job fails the run on mismatch), then builds and signs **both** the macOS and Windows installers into a draft release and publishes it.
- **Mobile:** `mobile-v*` tags trigger `mobile-release.yml`, which builds and uploads to TestFlight and the Play internal track; promotion to the public stores stays manual.
- **Release notes:** auto-generated - `release-notes.yml` runs on every `*-v*` tag push and fills the GitHub Release body via git-cliff (`cliff.toml`); the process is documented in the root [`RELEASING.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/RELEASING.md).

## Supply-chain security

An **Epic: Supply Chain Security Initiative** ([#1721](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1721)) tracks hardening the pipeline itself:

- **SBOM generation** with Syft ([#1722](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1722)) - **delivered**: `supply-chain.yml` runs [`scripts/security/supply-chain.sh`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/scripts/security/supply-chain.sh) (Syft pinned by SHA); documented in [`docs/security/supply-chain.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/security/supply-chain.md).
- **Dependabot** aligned to the `dev` branch ([#1764](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1764)) — delivered.
- **CI runtime reduction** and de-duplication of work ([#1591](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1591)) — delivered by the single-run pipeline (PR [#1939](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1939)).

Dependabot PRs are grouped (per-ecosystem update groups in `.github/dependabot.yml`) and exempt from the PR-title/commitlint gate — `pr-governance.yml` skips `dependabot[bot]` (PRs [#1856](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1856), [#1955](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1955)).

See [Security](Security) for the application-security side.

## Related

- [Code Quality Gates](Code-Quality-Gates) · [Release Process](Release-Process) · [Security](Security) · [Testing Strategy](Testing-Strategy)
