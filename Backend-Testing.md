# Backend: Testing

How the backend is tested. General strategy: [Testing Strategy](Testing-Strategy). Part of [Backend Overview](Backend-Overview).

## Runner and layout

- **Jest via `ts-jest`**, `testEnvironment: node`, config `apps/backend/jest.config.cjs` (`isolatedModules: true`, `diagnostics: false` for speed). Scripts: `pnpm test` (`jest`), `pnpm test:coverage`.
- Tests live under **`apps/backend/test/`** (`roots: ["<rootDir>/test"]`), mirroring `src/`: `test/routers` (~30), `test/controllers` (~40), `test/services` (~89), plus `test/models`, `middlewares`, `config`, `auth`, `labs`, `integrations`, `queues`, `utils`, `pdf`, `scripts`, `types`, and `test/app.test.ts` — **~234 test files** total (`testMatch: **/?(*.)+(spec|test).ts`).

## Setup

`test/jest.setup.ts` (setupFilesAfterEnv) forces the migration flags off for a deterministic baseline — `DUAL_WRITE_ENABLED=false`, `DUAL_WRITE_STRICT=false`, `READ_FROM_POSTGRES=false` — stubs `STREAM_API_KEY`/`SECRET`, and `jest.mock`s `src/utils/dual-write` so services don't dual-write in tests. MongoDB-backed tests use **`mongodb-memory-server`** (also available to `config/db.ts` via `USE_INMEMORY_DB`); Prisma is mapped to the real package source.

## Module mapping

`moduleNameMapper` points workspace packages at their source: `@yosemite-crew/database` → `packages/database/src/client.ts`, `@yosemite-crew/lib` → `packages/lib/src/index.ts`, other `@yosemite-crew/*` → `packages/*/src`, `src/*` → `<rootDir>/src/*`, and rewrites `.js` import specifiers to source.

## Coverage

Provider **v8**, output `coverage/`. `collectCoverageFrom` = `src/**/*.ts` with an explicit exclusion list (e.g. `middlewares/auth.ts`, `utils/dual-write.ts`, some lab/room/invite controllers). On `--coverage` runs, `workerIdleMemoryLimit: 512MB` avoids a known V8 coverage assertion on CI. SonarCloud config at `sonar-project.properties` — see [Code Quality Gates](Code-Quality-Gates).

## Related

- [Testing Strategy](Testing-Strategy) · [Code Quality Gates](Code-Quality-Gates) · [Data Layer](Data-Layer-and-Persistence)
