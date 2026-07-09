# Frontend: Public and Marketing Pages

The public-facing site — marketing, legal, and the developer landing — plus why these routes have a different CSP than the app. Part of [Frontend Overview](Frontend-Overview).

## The public route group

Everything under `src/app/(routes)/(public)` shares a layout that renders the public `Header`, a `Github` bar, and a `<main id="main-content">`. Routes include `signin`, `signup`, `forgot-password`, `pricing`, `about`/`about-us`, `contact`/`contact-us`, `pet-parents`, `pet-businesses`, `pms`, `overview`, `insights`, `book-demo`, `trust-center`, `privacy-policy`, `terms-and-conditions`, `dmca`, `accessibility` (+ `report`), and `developers` (+ `signin`, `signup`).

## The marketing feature

`features/marketing/`:

- `pages/LandingPage.tsx` (rendered by `(public)/page.tsx`), `HomePage/` (`FeatureBox`, `FocusCard`, `HomePageButtons`, `data.ts`), `PetOwner/`, `AboutUs/`, `PricingPage/`, `ContactusPage/`, `BookDemo/` (Cal.com embed via `@calcom/embed-react`), `DeveloperLanding/`.
- Shared `components/LandingPage/` (`LandingCard`, `StarRipple`). Legal pages live in `features/legal/`; developer marketing/portal UI in `features/developers/pages/`.

> The public site is being rebuilt under the **warm-bone redesign** ([#1772](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1772)) — "warm-bone" is the redesign's informal codename, not a code identifier; in the tree the site is simply `features/marketing`. See [Design System and Tokens](Design-System-and-Tokens).

## Developer sign-in

`(public)/developers/signin/page.tsx` reuses the auth `SignIn` component with `isDeveloper` and `redirectPath="/developers/home"`. Developers authenticate through the same Cognito client path as clinic staff, then land in the developer portal. See [Developer Portal](Developer-Portal).

## Why public routes have a looser CSP

Every `(public)` route is **outside** `STRICT_CSP_PATH_PREFIXES` in `src/middleware.ts`, so it receives `allowInlineScripts: true` (the CSP includes `'unsafe-inline'`, no nonce). These pages are largely statically renderable and rely on inline-script tolerance (Next.js bootstrap, animation libs). The strict nonce CSP is reserved for `(app)` routes, which is why the app layout forces dynamic rendering. This split is deliberate: a nonce CSP breaks statically-generated public routes because there's no per-request nonce in pre-rendered scripts. The Playwright public suite (`e2e/`) catches regressions here that unit tests miss.

## Related

- [Frontend Overview](Frontend-Overview) · [Design System and Tokens](Design-System-and-Tokens) · [Analytics (PostHog)](Analytics-PostHog) · [Developer Portal](Developer-Portal)
