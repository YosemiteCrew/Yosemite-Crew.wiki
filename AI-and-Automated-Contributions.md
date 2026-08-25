# AI and Automated Contributions

Yosemite Crew is built with heavy use of AI coding agents (Claude Code, OpenAI Codex, and compatible tools), and the repo has an explicit policy for them. **[AGENTS.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/AGENTS.md) is canonical**; this page summarizes it.

## A hierarchy of agent guides

`AGENTS.md` is auto-loaded by compatible agents and is the **root** of a hierarchy — the relevant per-app file is read before working in that workspace:

| File | Scope |
|------|-------|
| `AGENTS.md` (root) | Monorepo-wide rules |
| `apps/frontend/AGENTS.md` | Frontend: design system, Sonar, testing |
| `apps/backend/AGENTS.md` | Backend: Express, validation, services |
| `apps/desktop/AGENTS.md` | Desktop: Electron shell, CSP, Sonar |
| `apps/mobileAppYC/AGENTS.md` | Mobile: React Native, Redux, navigation |
| `packages/AGENTS.md` | Shared packages |

Claude Code users get the same rules structured as skills in `.claude/skills/`.

## Required workflow for agents

1. Make the **smallest safe change** for the request.
2. Keep code, tests, and docs in sync; for any behavior/contract change, add or update **targeted tests in the same batch**.
3. Before every checkpoint, run and **report** lint + type-check + targeted tests for each touched workspace — never fabricate or omit results.
4. When resuming interrupted work, inspect `git status` first and preserve uncommitted changes unless told otherwise.
5. Prefer targeted Jest runs (`--testPathPatterns` - plural since Jest 30); full runs only when explicitly needed.
6. Respect the [coverage mandate](Testing-Strategy) (new files ≥ 90%).
7. Never commit secrets; never add co-author/signature lines; never use `--no-verify`.

## Quality expectations

- Prefer strict typing; keep PRs focused and reversible.
- **Never expose backend enums/acronyms in user-facing text** — map to plain language.
- State assumptions and unresolved risks. **Do not claim checks were run unless they were run**, and do not fabricate command output or external facts.

## Why this matters

A large share of contributions here are agent-authored. The policy exists so that automated speed doesn't erode the [engineering standards](Engineering-Standards), [testing](Testing-Strategy), and [quality gates](Code-Quality-Gates) that keep a health-data platform trustworthy. Human review and the CI gates remain the backstop — see [Contributing and Governance](Contributing-and-Governance).

## Related

- [Engineering Standards](Engineering-Standards) · [Testing Strategy](Testing-Strategy) · [Code Quality Gates](Code-Quality-Gates) · [Contributing and Governance](Contributing-and-Governance)
