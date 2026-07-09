# Plans: Companion and Clinical History

Replacing the appointment-only companion history with a **unified, org-scoped medical-history timeline** that pulls together appointments, tasks, SOAP/forms, documents, lab results, and finance events — presented through one reusable component.

## Backend: the unified timeline

> **Canonical source:** [`companion-history-backend-guide.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/companion-history-backend-guide.md)

Replaces the appointment-only companion history with an org-scoped, unified medical-history timeline aggregating: appointments, tasks, SOAP notes and form submissions, documents, IDEXX lab results, and finance events — into a single chronological view per companion.

## Frontend: the History component

> **Canonical source:** [`companion-history-frontend-guide.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/companion-history-frontend-guide.md)

A reusable **`History`** component presenting the unified clinical timeline in both the appointment modal and the companion modal, replacing the current appointment-only list.

## Why it matters

Clinical decisions need the whole picture of a patient, not just the current visit. Centralizing history behind one backend contract and one component keeps web and (future) mobile consistent and makes lab/finance/clinical events first-class in the record.

## Related

- [Backend: Organizations and Companions](Backend-Organizations-and-Companions) · [FHIR and Interoperability](FHIR-and-Interoperability) · [Frontend: PMS UI](Frontend-PMS-UI)
