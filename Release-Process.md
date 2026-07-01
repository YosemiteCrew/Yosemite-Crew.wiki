# Release Process

Full detail lives in [RELEASING.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/RELEASING.md) in the main repo. This page is a summary so you don't have to clone the repo just to find out where a release lives.

## Branch model

`dev` (integration, PR target) → `main` (release-ready). Releases are cut from `main` once CI is green.

## How each app ships

Different apps in this monorepo ship differently — there isn't one unified release mechanism:

- **Frontend / PIMS (web)** — continuously deployed on every push to `main`/`dev`. Separately, `pims-vX.Y.Z-beta` tags mark named release points for changelog purposes (deployment doesn't wait on the tag).
- **Backend** — discrete tagged releases (`backend-vX.Y.Z-beta`), currently cut manually.
- **Mobile** — discrete tagged releases (`mobile-vX.Y.Z-iOS-vA.B`); app store submission is a separate manual step.
- **Desktop** — discrete tagged releases (`desktop-vX.Y.Z-beta`); the only component with a fully CI-automated release build today.

## Where to find release notes

[GitHub Releases](https://github.com/YosemiteCrew/Yosemite-Crew/releases) — notes are auto-generated from Conventional Commits on every tag push (see `RELEASING.md` § Release notes are generated, not hand-written), so you don't need to ask a maintainer what changed between two tags.

## Versioning

SemVer per component, with a `-beta` pre-release suffix while a component is still stabilizing. `package.json` version fields are **not** synced to release tags today — the git tag is the source of truth for a component's shipped version.
