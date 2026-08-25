# Contributing and Governance

How changes are proposed, reviewed, and land. This page fans out to the canonical policy documents in the repo — kept deliberately short so it doesn't drift. **If something here disagrees with a linked repo doc, the repo doc wins.**

## Start here

- [CONTRIBUTING.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/CONTRIBUTING.md) — setup, branch/PR flow, local quality gates, secret hygiene.
- [docs/engineering-standards.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/engineering-standards.md) — PR standard, Definition of Done, testing/security expectations (mirrored at [Engineering Standards](Engineering-Standards)).
- [CODE_OF_CONDUCT.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/CODE_OF_CONDUCT.md).
- [SECURITY.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/SECURITY.md) — how to report a vulnerability (see [Security](Security)).
- [AGENTS.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/AGENTS.md) — policy for AI/automated contributions (see [AI and Automated Contributions](AI-and-Automated-Contributions)).

## Branch model

`dev` (integration, PR target) → `main` (release-ready). Branch from `dev`, open PRs against `dev`. The model is machine-enforced: `promotion-guard.yml` only allows `dev` as the head for PRs into `main` (bot PRs are auto-retargeted at `dev`; humans can override with the `main-direct` label), and `back-merge.yml` opens a back-merge PR into `dev` on every push to `main`. Full detail: [Release Process](Release-Process).

## How a change lands

1. **Discuss first for anything non-trivial.** Bugs: open an issue with reproduction steps. Features: open an issue to align on scope before implementation; small improvements can go straight to a PR.
2. **Branch from `dev`**, make the smallest safe change, keep code + tests + docs in sync.
3. **Pass local gates** (`lint`, `type-check`, `test`, `build`) and the [pre-push Sonar gate](Code-Quality-Gates) before pushing.
4. **Open the PR against `dev`** with a conventional title, a summary of what/why/impact, validation steps, and screenshots for UI. Link the related issue.
5. **CI must be green** and the [quality gates](Code-Quality-Gates) satisfied before merge.

## Commit and PR format

Every commit and PR title must follow:

```
<type>(<scope>): <subject>
```

Enforced by `commitlint` (locally via Husky and in CI via the PR-title gate). The **canonical, enforced** list lives in [`commitlint.config.cjs`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/commitlint.config.cjs) — intentionally not re-copied here so a second copy can't drift. For reference:

- **type:** `feat` · `fix` · `docs` · `style` · `refactor` · `perf` · `test` · `build` · `ci` · `chore` · `revert`
- **scope:** `backend` · `frontend` · `mobile` · `desktop` · `dev-docs` · `types` · `fhir` · `repo` · `ci` · `docs` · `lib` · `auth` · `database` (use `repo` for cross-workspace changes)
- Subject imperative and concise; header max 100 chars.

> A PR-title gate in CI requires a **scope** — a scopeless title passes local commitlint but reds the PR.

```
feat(frontend): add appointment calendar filters
fix(backend): prevent duplicate invoice generation
```

## Issue and PR templates

Bug reports go through a structured GitHub issue form (`bug_report.yml`, since PR [#1862](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1862)) — fill every required field. For the remaining markdown templates in [`.github/ISSUE_TEMPLATE/`](https://github.com/YosemiteCrew/Yosemite-Crew/tree/main/.github/ISSUE_TEMPLATE) (`feature_request.md`, `custom.md`) and [`.github/PULL_REQUEST_TEMPLATE.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/.github/PULL_REQUEST_TEMPLATE.md), follow the section headings exactly — not just the style rules.

## After merge

```bash
git push origin --delete your-branch
git checkout dev && git pull --ff upstream dev
git branch -D your-branch
```

## Architecture decisions and releases

- Significant, hard-to-reverse decisions get an ADR — see [ADR Index](ADR-Index).
- How releases are cut: [Release Process](Release-Process).
