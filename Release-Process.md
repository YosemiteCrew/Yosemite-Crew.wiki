# Release Process

How Yosemite Crew actually ships today. This documents the versioning already in use across tags and GitHub Releases — it does not introduce a new scheme.

> **Canonical source:** `RELEASING.md` — currently on branch [`docs/release-process`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/docs/release-process/RELEASING.md) (PR [#1752](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1752), pending merge; moves to `main` on merge). This page reproduces it so you don't need the branch to find out how releases work; if the two differ, the repo file wins.

## Branch model

- **`dev`** — integration branch. All PRs target `dev`.
- **`main`** — release-ready. Cut a release by merging `dev` into `main` once CI is green, then tagging on `main`.
- **Hotfix** — branch from `main`, fix, patch-tag directly (skip the `dev` queue for the fix), then back-merge `main` into `dev` so the fix isn't lost on the next release cut.

## Two release shapes

Different apps ship on different cadences to different targets, so there is **no single unified release mechanism**:

| App | Mechanism | Trigger |
|-----|-----------|---------|
| **`apps/frontend` / PIMS (web)** | Continuous deployment **plus** a versioned tag line | Every push to `main`/`dev` touching frontend paths auto-deploys (`cd-frontend.yaml`). Separately, `pims-vX.Y.Z-beta` tags mark named release points for changelog purposes — deployment doesn't wait on the tag. Tagging is **manual**. (Older tags used the `pms-v` spelling; `pims-v` is current going forward — worth normalizing.) |
| **`apps/backend`** | Discrete tagged release | Manual: tag `backend-vX.Y.Z[-beta]`, then `gh release create`. **Not yet CI-automated.** |
| **`apps/mobileAppYC`** | Discrete tagged release | Manual: tag `mobile-vX.Y.Z-iOS-vA.B`, then `gh release create`. App-store submission is a separate manual step. |
| **`apps/desktop`** | Discrete tagged release, **CI-built** | Tag `desktop-vX.Y.Z-beta` → `desktop-release.yml` builds and publishes the Windows installer automatically. The only fully CI-automated release build today. |

Each component versions independently with **SemVer** plus a `-beta` pre-release suffix while stabilizing.

> **`package.json` versions are NOT synced to tags** (e.g. `apps/backend/package.json` may read `0.0.0`). The **git tag is the source of truth** for a component's shipped version — don't infer a version from `package.json`.

## Release checklist

1. Confirm CI is green on `main` for the commit you're about to tag.
2. Pick the version per SemVer (breaking → major, new capability → minor, fix-only → patch), keeping `-beta` while pre-1.0.
3. Tag with the component prefix: `git tag backend-v1.4.0-beta && git push origin backend-v1.4.0-beta`.
4. If no GitHub Release exists for the tag, create one: `gh release create backend-v1.4.0-beta --title "backend v1.4.0-beta"`. Write the notes by hand for now — automatic generation is pending PR [#1752](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1752) (below).
5. Smoke-test the deployed/published artifact.

## Release notes: generated, not hand-written (pending PR #1752)

Commit messages are already enforced into `<type>(<scope>): <subject>` by commitlint and the PR-title gate, so every commit reaching `main` carries the structure a changelog needs. PR [#1752](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1752) (branch `docs/release-process`, **still open** — not yet on any merged branch) builds on that: `cliff.toml` configures [git-cliff](https://git-cliff.org) to group commits by Conventional Commit type, and a `release-notes.yml` workflow runs on every `*-v*` tag push — it finds the previous tag sharing the same component prefix, runs git-cliff over the range, and attaches the result to the GitHub Release (creating it first if needed). Nothing is committed back to `main`/`dev`. **Until #1752 merges, tagging produces no automatic notes — write them manually.**

Once merged, preview locally before tagging (`cliff.toml` currently lives on the PR branch):

```bash
git-cliff <previous-tag>..HEAD --config cliff.toml
```

## What this does not (yet) do

- Backend / PIMS / mobile releases are still **manually tagged** — #1752 (once merged) automates only the notes, not the decision of when/what to release or the artifact build/publish (except desktop).
- `package.json` versions are not wired to tags — doing so would need per-app release automation (Changesets / release-please), left for a future ADR.

## Where to find release notes

[GitHub Releases](https://github.com/YosemiteCrew/Yosemite-Crew/releases) — currently created manually with `gh release create`; auto-generation from Conventional Commits on tag push arrives with PR [#1752](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1752).

## Related

- [Contributing and Governance](Contributing-and-Governance) · [CI/CD Pipeline](CICD-Pipeline) · [Engineering Standards](Engineering-Standards)
