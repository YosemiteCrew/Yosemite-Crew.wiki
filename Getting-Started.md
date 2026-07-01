# Getting Started

Fastest path to a running local environment. For anything not covered here (Husky hooks, secret scanning, local quality gates, the full PR checklist), [CONTRIBUTING.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/CONTRIBUTING.md) in the main repo is the authoritative source — this page won't duplicate it.

## 1. Fork and clone

```bash
git clone https://github.com/<your-fork>/Yosemite-Crew.git
cd Yosemite-Crew
```

## 2. Install dependencies

```bash
pnpm install
```

This also runs `prepare`, which installs the Husky git hooks (commit-msg linting, staged-secret scanning) — don't skip it.

## 3. Run an app

Each app is a separate workspace; use `--filter` to scope commands rather than running everything:

```bash
pnpm run dev --filter backend    # API server (tsx watch)
pnpm run dev --filter frontend   # Next.js web app (Turbopack)
```

`apps/mobileAppYC` (React Native) and `apps/desktop` (Electron) have their own platform-specific run steps — see each app's own `README.md`/`AGENTS.md` in the repo, since those involve simulators/native toolchains this page can't shortcut.

## 4. Branch and open a PR

```bash
git checkout -b feat/your-change   # branch from dev, not main
```

PRs target `dev`. Commit messages and PR titles must follow `<type>(<scope>): <subject>` (enforced by commitlint + CI) — see [Contributing & Governance](./Contributing-and-Governance) for the allowed types/scopes.

## Before you open the PR

```bash
pnpm run lint
pnpm run type-check
pnpm run test
pnpm run build
```

Full detail on local quality gates, security/secret hygiene, and the after-merge cleanup flow: [CONTRIBUTING.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/CONTRIBUTING.md#local-quality-gates).

## Need help?

- Open a GitHub issue for bugs/features.
- [Discussions](https://github.com/YosemiteCrew/Yosemite-Crew/discussions) for questions.
- [Discord](https://discord.com/invite/yosemitecrew) for real-time chat.
