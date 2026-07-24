# Product Overview

Yosemite Crew is an **open-source operating system for animal health**. At its core is a free, fully customizable **Practice Management System (PMS/PIMS)** that unifies pet-care operations across three audiences: pet owners, veterinary clinics, and developers.

## For pet owners

A React Native mobile app to:

- **Book and manage care** — schedule appointments, virtual consultations, and manage pet health records in one place.
- **Access care anywhere** — reach quality veterinary care regardless of location or mobility, with reminders, documents, and clinical reference content (e.g. the Merck Veterinary Manual).

See [Mobile Overview](Mobile-Overview).

## For veterinary clinics and pet-care providers

The web (and desktop) PIMS to run the practice:

- **Streamlined operations** — appointment scheduling, the clinical workflow (SOAP, vitals, prescriptions, treatment plans), inventory, and billing, with realtime sync across the team.
- **Customization without lock-in** — open source and self-hostable; tailor the system instead of renting a rigid SaaS. Integrations (labs, payments, AI) plug in behind stable interfaces.
- **Security and compliance** — org-scoped data, controlled-substance logging, and alignment with regulatory standards. See [Compliance and Certifications](Compliance-and-Certifications).
- **Scales with the practice** — from a single clinic to multi-site, backed by an active contributor community.

See [Frontend Overview](Frontend-Overview) and [Desktop PIMS Shell](Desktop-PIMS-Shell).

## For developers

A first-class developer platform — the product is designed as **infrastructure**, in the spirit of the WordPress plugin model:

- **Build on the APIs** — public APIs and OpenAPI docs (`apps/dev-docs`) let developers extend the PIMS today. An MCP server and a `create-yosemite-app` starter are in development ([#1787](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1787) / PR [#1788](https://github.com/YosemiteCrew/Yosemite-Crew/pull/1788)).
- **Your own tenant** (in development) — sign up, provision a tenant, and customize a PIMS ([#1582](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1582)); an in-browser AI editing agent that drafts config changes is designed in [ADR-0005](ADR-0005-AI-Editing-Agent-Security).
- **Bring your own keys** — integrations are free; orgs/developers supply their own provider keys.

See [Developer Portal](Developer-Portal).

## The shape of the system

One backend owns all business logic; web, mobile, desktop, and third-party apps are clients of the same API. Data is modeled against FHIR R4 for interoperability, stored in Postgres, and kept in sync across devices over a realtime event bus. See [Architecture Overview](Architecture-Overview).

## Learn the language

New to veterinary or platform terminology used here? See the [Domain Glossary](Domain-Glossary).

## Related

- [Architecture Overview](Architecture-Overview) · [Domain Glossary](Domain-Glossary) · [Compliance and Certifications](Compliance-and-Certifications) · [Roadmap](Roadmap)
