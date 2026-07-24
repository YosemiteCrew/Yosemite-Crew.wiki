# Frontend: Public and Marketing Pages

The public-facing site — marketing, legal, and the developer landing — plus why these routes have a different CSP than the app. Part of [Frontend Overview](Frontend-Overview).

## The public route group

Everything under `src/app/(routes)/(public)` shares a pass-through layout that injects a pre-paint theme script and the shared marketing stylesheet; page chrome comes from the marketing `site/` shells (`MarketingShell` for marketing pages, `AuthShell` for auth pages). Routes include `signin`, `signup`, `forgot-password`, `reset-password`, `verify-email`, `auth` (OAuth callback), `pricing`, `about`/`about-us`, `contact`/`contact-us`, `pet-parents`, `pet-businesses`, `pms`, `overview`, `insights`, `book-demo`, `trust-center`, `privacy-policy`, `terms-and-conditions`, `impressum`, `dmca`, `accessibility` (+ `report`), `application`, `payment-status`, `success`, and `developers` (+ `signin`, `signup`).

## The marketing feature

`features/marketing/`:

- `pages/` — `Home` (rendered by `(public)/page.tsx`), `About`, `PetParents`, `PetBusinesses`, `Pricing`, `ContactusPage`, `BookDemo` (Cal.com embed via `@calcom/embed-react`), `Insights`, `DevelopersPage`.
- `site/` — the shared site chrome and utilities: `MarketingShell`, `AuthShell`, `SiteNav`, `SiteFooter`, `ThemeToggle`, `LegalDoc`, `motion.tsx`, `marketing.css`. Legal pages live in `features/legal/`; developer portal UI in `features/developers/pages/`.

> The public site was rebuilt under the **warm-bone redesign** — landed via PR [#1773](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1773) (merged 2026-07-18) with follow-ups [#1876](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1876)/[#1877](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1877)/[#1878](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1878); epic [#1772](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1772) has since closed (2026-07-24). "Warm-bone" is the redesign's informal codename, not a code identifier; in the tree the site is simply `features/marketing`. See [Design System and Tokens](Design-System-and-Tokens).

## Developer sign-in

`(public)/developers/signin/page.tsx` reuses the auth `SignIn` component with `isDeveloper` and `redirectPath="/developers/home"`. Developers authenticate through the same SuperTokens client path as clinic staff (PR [#1763](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1763)), with optional **"Continue with GitHub"** via the SuperTokens ThirdParty recipe (`features/auth/lib/githubOAuth.ts`, gated on `NEXT_PUBLIC_AUTH_GITHUB_ENABLED`, callback at `/auth/callback`), then land in the developer portal. See [Developer Portal](Developer-Portal).

## Why public routes have a looser CSP

Every `(public)` route is **outside** `STRICT_CSP_PATH_PREFIXES` in `src/middleware.ts`, so it receives `allowInlineScripts: true` (the CSP includes `'unsafe-inline'`, no nonce). These pages are largely statically renderable and rely on inline-script tolerance (Next.js bootstrap, animation libs). The strict nonce CSP is reserved for `(app)` routes, which is why the app layout forces dynamic rendering. This split is deliberate: a nonce CSP breaks statically-generated public routes because there's no per-request nonce in pre-rendered scripts. The Playwright public suite (`e2e/`) catches regressions here that unit tests miss.

## Related

- [Frontend Overview](Frontend-Overview) · [Design System and Tokens](Design-System-and-Tokens) · [Analytics (PostHog)](Analytics-PostHog) · [Developer Portal](Developer-Portal)
