# CI/CD Pipeline

What runs on a PR and how each app deploys. The workflow files in [`.github/workflows/`](https://github.com/YosemiteCrew/Yosemite-Crew/tree/main/.github/workflows) are canonical — this page is the map.

## Continuous integration (on PRs)

A representative set of the checks that gate a PR (see the workflows directory for the current, exact list):

| Workflow | Purpose | Gates |
|----------|---------|-------|
| `CI` (`ci.yaml`) | The single-run pipeline (PR [#1939](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1939), merged 2026-07-20): one orchestrator calling reusable stages in the same run — `_core.yaml` (detect affected workspaces, build shared artifacts once, lint/type-check), `_test.yaml` (sharded Jest suites with per-app coverage floors; includes the jest-axe a11y specs), `_sonar.yaml` (scan-only SonarCloud consuming the test stage's coverage), and `frontend-quality.yml` (bundle budgets + Lighthouse) | all PRs, pushes to `main`/`dev`, merge queue, dispatch |
| `sonar-cloud-analysis` | Nightly full type-aware SonarCloud analysis (schedule + dispatch); PR/push Sonar runs as the scan-only `_sonar` stage inside `CI` — see [Code Quality Gates](Code-Quality-Gates) | nightly cron + manual dispatch (no longer runs on PRs) |
| `frontend-quality` | Reusable bundle-budget + Lighthouse stage, `workflow_call`-only — invoked from `ci.yaml`, not triggered on its own | via `CI` |
| `frontend-e2e` | Playwright E2E | frontend-path PRs (public smoke + a11y only; the credentialed auth suite is dispatch-only behind the `e2e` environment after [#1869](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1869)) |
| `chromatic` | Visual regression (Storybook) | component changes |
| `codeql` | CodeQL security analysis | push (`main`/`dev`) + PRs + weekly schedule (push trigger restored by [#1937](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1937)) |
| `dependency-review` | Dependency vulnerability scan | all PRs |
| `secret-scan` | Gitleaks secret detection | all PRs |
| `pr-governance` | PR-title / conventional-commit gate | all PRs |

> The former `ci-affected`, `frontend-a11y`, and `dev-docs-build` workflows were deleted in PR #1939 — their jobs now run as stages of `ci.yaml` (jest-axe a11y specs run as ordinary frontend Jest specs inside the `_test` shards).

> The PR-title gate **requires a scope** — a scopeless title passes local commitlint but reds the PR. See [Contributing and Governance](Contributing-and-Governance).

CI is configured to **cancel in-progress runs** when a branch is pushed again. A **CONFLICTING/DIRTY** PR silently skips `pull_request`-triggered Actions (only always-on scanners like GitGuardian/Aikido run) — check `mergeStateStatus`, merge `dev`, reinstall, and push before relying on CI.

## Continuous deployment

Deployment is per-app and not unified — full detail in [Release Process](Release-Process):

- **Frontend / PIMS (web):** continuously deployed on every push to `main`/`dev` touching frontend paths (`cd-frontend.yaml`); `pims-v*` tags label release points.
- **Desktop:** tag `desktop-v*` triggers `desktop-release.yml`, which builds and publishes the Windows installer — the only fully CI-automated release build.
- **Backend / mobile:** manually tagged discrete releases (not yet CI-automated).
- **Release notes:** currently hand-written (`gh release create`); git-cliff automation (`release-notes.yml`) is pending in PR [#1752](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1752), not yet merged.

## Supply-chain security

An **Epic: Supply Chain Security Initiative** ([#1721](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1721)) tracks hardening the pipeline itself:

- **SBOM generation** with Syft ([#1722](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1722)) — still open.
- **Dependabot** aligned to the `dev` branch ([#1764](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1764)) — delivered.
- **CI runtime reduction** and de-duplication of work ([#1591](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1591)) — delivered by the single-run pipeline (PR [#1939](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1939)).

Dependabot PRs are grouped (per-ecosystem update groups in `.github/dependabot.yml`) and exempt from the PR-title/commitlint gate — `pr-governance.yml` skips `dependabot[bot]` (PRs [#1856](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1856), [#1955](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1955)).

See [Security](Security) for the application-security side.

## Related

- [Code Quality Gates](Code-Quality-Gates) · [Release Process](Release-Process) · [Security](Security) · [Testing Strategy](Testing-Strategy)
