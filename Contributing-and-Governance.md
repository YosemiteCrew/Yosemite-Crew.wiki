# Contributing & Governance

One page fanning out to the actual policy documents — kept short deliberately so it doesn't drift out of sync with them. If something here disagrees with the linked repo doc, the repo doc wins.

## Start here

- [CONTRIBUTING.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/CONTRIBUTING.md) — setup, branch/PR flow, local quality gates, security/secret hygiene.
- [docs/engineering-standards.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/engineering-standards.md) — PR standard, definition of done, testing/security expectations.
- [CODE_OF_CONDUCT.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/CODE_OF_CONDUCT.md)
- [SECURITY.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/SECURITY.md) — how to report a vulnerability.
- [AGENTS.md](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/AGENTS.md) — policy for AI/automated contributions.

## Commit & PR format

Every commit and PR title must follow:

```
<type>(<scope>): <subject>
```

The allowed `type` and `scope` values are enforced by CI and are defined in exactly one place — [commitlint.config.cjs](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/commitlint.config.cjs) — intentionally not copied here, since a second copy would eventually drift from the enforced one. Two examples to get the shape right:

```
feat(frontend): add appointment calendar filters
fix(backend): prevent duplicate invoice generation
```

## Architecture decisions

Significant, hard-to-reverse decisions get an ADR. See [Architecture Decision Records](./Architecture-Decision-Records).

## Releases

See [Release Process](./Release-Process).
