# Incident and Status Page

How platform health is surfaced and how incidents are communicated.

## Status page

Platform status is published via a **status page** (OpenStatus). It gives users and integrators a single place to see uptime and any ongoing incidents.

## Automating incident creation

Today, incidents are largely posted manually. [Issue #1608](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1608) tracks **automating status-page incidents via an OpenStatus agent webhook** — so a detected outage opens (and updates) an incident without a human copy-pasting. This closes the loop between monitoring and public communication.

## Related monitoring

- **Application quality/security signals** flow through SonarCloud, CodeQL, and Aikido — see [Code Quality Gates](Code-Quality-Gates) and [Security](Security).
- **Realtime/backend health** during an incident: the [Realtime Setup](Realtime-Setup) scaling notes describe graceful degradation (e.g. Redis outages don't fail mutations).

## Reporting a security incident

Security vulnerabilities are **not** handled through the status page — follow the confidential process in [Security](Security).

## Related

- [Security](Security) · [CI/CD Pipeline](CICD-Pipeline) · [Realtime Setup](Realtime-Setup) · [Roadmap](Roadmap)
