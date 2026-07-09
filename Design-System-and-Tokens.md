# Design System and Tokens

How the UI stays consistent and on-brand across web and mobile. The token layer lives in **`packages/design-tokens`**; the umbrella plan is [Frontend Convergence](Plans-Frontend-Convergence).

## One token vocabulary, two platforms

`packages/design-tokens` is the single source of styling primitives (color, type, spacing, radii) consumed by both the web app and the mobile app, so the two can't drift apart on brand. Web components read semantic tokens; mobile maps the same tokens through its theming layer. See [Shared Packages](Shared-Packages).

## The warm-bone redesign

An active visual overhaul — internally the **"warm-bone"** palette — is rolling across every surface:

| Surface | Workstream |
|---------|-----------|
| Web PIMS (light + dark) | [#1798](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1798) |
| Mobile app | [#1791](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1791) |
| Public marketing site | [#1772](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1772) |

These share a common token foundation. A few themes that recur in the work:

- **Theme foundation first, then ripple.** A shared token layer lands, then components swap to it (e.g. via a `useTheme` hook on mobile) so the change propagates rather than being re-implemented per screen.
- **Dark mode** is part of the web + mobile redesign, gated behind the token work.
- **Static routes and CSP:** on the web app, a nonce-based CSP breaks statically-generated public routes (no per-request nonce in pre-rendered scripts) — those routes keep `unsafe-inline`; app routes get the nonce/pre-paint treatment. Playwright's public suite catches regressions unit tests miss.

## Component library and Storybook

The [Frontend Convergence plan](Plans-Frontend-Convergence) normalizes the web component library (Button, Card, Badge, and the rest) and introduces **Storybook**, with **Chromatic** visual-regression in CI ([CI/CD Pipeline](CICD-Pipeline)). Component work follows the repo's `frontend-design` guidance (the design system, tokens, and styling conventions).

## Accessibility is part of design

Color is never the sole carrier of meaning, interactive elements carry ARIA, and components ship a jest-axe check. The full standard is in [Accessibility](Accessibility).

## Design source

Product design lives in [Figma](https://www.figma.com/design/NAAV4XGcJ6FlGXGK68AUbp/Yosemite-Crew).

## Related

- [Frontend Convergence](Plans-Frontend-Convergence) · [Accessibility](Accessibility) · [Shared Packages](Shared-Packages) · [Frontend Overview](Frontend-Overview) · [Mobile: Shared Components and UI](Mobile-Shared-Components-and-UI)
