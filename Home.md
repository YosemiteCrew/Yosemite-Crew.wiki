<p align="center">
  <a href="https://yosemitecrew.com/">
    <img src="https://d2il6osz49gpup.cloudfront.net/YC.svg" width="180px" alt="Yosemite Crew logo" />
  </a>
</p>

<h1 align="center">Yosemite Crew Engineering Wiki</h1>

<p align="center"><b>The open-source operating system for animal health.</b></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/YosemiteCrew/Yosemite-Crew/main/apps/desktop/resources/screenshots/dashboard.png" width="860" alt="Yosemite Crew PIMS dashboard" />
  <br/><sub><i>The Yosemite Crew PIMS - the unified dashboard a veterinary practice runs on.</i></sub>
</p>

Yosemite Crew is a free, fully customizable **Practice Management System (PMS)** for veterinary care, bringing pet owners, veterinary clinics, and developers into one ecosystem. It is a product of **DuneXploration UG (haftungsbeschränkt)** and aligns with SOC 2 (Type I report available), ISO 27001:2022, and GDPR.

This wiki is the **structured knowledge base for building, extending, and operating** Yosemite Crew: architecture, per-subsystem walkthroughs, the decisions behind the code (ADRs), every active design plan, and the roadmap. It complements — and does not replace — the canonical sources:

- **Code and canonical docs** live in the [main repository](https://github.com/YosemiteCrew/Yosemite-Crew). Where a wiki page and the repo disagree, the repo wins.
- **[DeepWiki](https://deepwiki.com/YosemiteCrew/Yosemite-Crew)** is an auto-generated, ask-anything companion indexed from the code — use it for code-level Q&A; use this wiki for curated, decision-level and cross-cutting context.

> New here? Start with **[Product Overview](Product-Overview)** (what it is), then **[Architecture Overview](Architecture-Overview)** (how it fits together), then **[Getting Started](Getting-Started)** (run it locally).

---

## Explore the wiki

### Product & Domain
What Yosemite Crew is, for whom, and the language we use.
- **[Product Overview](Product-Overview)** — the three audiences: pet owners, clinics, developers.
- **[Domain Glossary](Domain-Glossary)** — PIMS, org/tenant, companion, SOAP, FHIR and friends.
- **[Compliance and Certifications](Compliance-and-Certifications)** — SOC 2, ISO 27001, GDPR, EU accessibility (BFSG/EAA).

### Architecture
How the system fits together and why.
- **[Architecture Overview](Architecture-Overview)** — the monorepo map and request flow.
- [Data Layer](Data-Layer-and-Persistence) · [Auth & Identity](Authentication-and-Identity) · [Payments](Payments-Architecture) · [Realtime & Notifications](Realtime-and-Notifications) · [ActivityPub Federation](ActivityPub-Federation) · [FHIR & Interoperability](FHIR-and-Interoperability) · [Multi-Tenancy & RBAC](Multi-Tenancy-and-RBAC) · [Shared Packages](Shared-Packages).

### Applications
Per-app, per-subsystem deep dives.
- **Backend** ([overview](Backend-Overview)) · **Frontend / PIMS web** ([overview](Frontend-Overview)) · **Mobile** ([overview](Mobile-Overview)) · [Desktop](Desktop-PIMS-Shell) · [Developer Portal](Developer-Portal) · [SuperAdmin](SuperAdmin).

### Decisions (ADRs)
The architectural decisions that shaped the code, with the context and trade-offs behind each.
- **[ADR Index](ADR-Index)** — the full log and the process for adding one.

### Design Docs & Plans
The engineering plans behind current and upcoming work.
- **[Plans Index](Plans-Index)** — payments, auth, support chat, clinical history, and more.

### Roadmap
Where the product is going.
- **[Roadmap](Roadmap)** (Now / Next / Later) · **[Future-Scope Register](Future-Scope-Register)** · [Feature Backlog](Feature-Backlog).

### Engineering Handbook
How to build here.
- **[Getting Started](Getting-Started)** · [Contributing & Governance](Contributing-and-Governance) · [Engineering Standards](Engineering-Standards) · [Testing Strategy](Testing-Strategy) · [Code Quality Gates](Code-Quality-Gates) · [CI/CD](CICD-Pipeline) · [Security](Security) · [Release Process](Release-Process) · [AI Contributions](AI-and-Automated-Contributions).

### Design & Operations
- [Design System and Tokens](Design-System-and-Tokens) · [Accessibility](Accessibility) · [Operations runbooks](Notifications-Setup).

---

## Contributing to this wiki

This wiki is maintained as documentation-as-code. Keep pages accurate, link to the repo as the source of truth for anything that changes with the code, and follow the conventions in the **[Wiki Style Guide](Wiki-Style-Guide)**.

## Join the community

- Questions and ideas: [GitHub Discussions](https://github.com/YosemiteCrew/Yosemite-Crew/discussions)
- Real-time chat: [Discord](https://discord.gg/SwM6mX85KD)
- Report a vulnerability: see [Security](Security)
