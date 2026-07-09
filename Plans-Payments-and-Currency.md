# Plans: Payments and Currency

Making money currency-aware end to end, plus a payment contract for mobile-booked appointments. Architecture context: [Payments Architecture](Payments-Architecture) and [ADR-0002](ADR-0002-Stripe-Direct-Charges). Roadmap: payment-gateway abstraction epic [#1659](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1659).

## Multi-currency rollout (EUR / USD / GBP)

The currency work spans three coordinated guides so backend truth, web, and mobile don't diverge:

| Guide | Canonical source | Scope |
|-------|------------------|-------|
| Backend + Stripe | [`currency-backend-stripe-implementation-guide.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/currency-backend-stripe-implementation-guide.md) | Clean EUR/USD/GBP across invoices, payments, inventory, expenses, subscriptions, and pricing without breaking shared data contracts. |
| Web | [`currency-frontend-web-implementation-guide.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/currency-frontend-web-implementation-guide.md) | Remove hardcoded currency behavior in `apps/frontend`; one presentation system for EUR/USD/GBP. |
| Mobile | [`currency-mobile-implementation-guide.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/currency-mobile-implementation-guide.md) | Move `apps/mobileAppYC` from partial EUR/USD to full EUR/USD/GBP aligned with backend + web. |

**Key principle:** currency is chosen at org onboarding and **immutable** afterward (`localeFinalized`); amounts are stored in minor units with an ISO 4217 code; a single formatter drives presentation everywhere.

## Invoice linking for mobile-booked appointments

> **Canonical source:** [`backend-invoice-linking-for-mobile-booked-appointments.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/backend-invoice-linking-for-mobile-booked-appointments.md)

A backend payment contract so PMS-web staff always get **"pay in cash"** and **"generate and mail payment link"** options for an appointment — regardless of whether it was booked on mobile (Stripe-only) or on web. Ensures the billing surface is consistent across booking channels.

## Related

- [Payments Architecture](Payments-Architecture) · [ADR-0002](ADR-0002-Stripe-Direct-Charges) · [Backend: Billing](Backend-Billing-Invoices-Subscriptions) · [Roadmap](Roadmap)
