# Plans: Clinical Terms / SOAP

> **Canonical source:** [`clinical-terms-soap-frontend-guide.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/clinical-terms-soap-frontend-guide.md)

Add **inline clinical-term autocomplete** to the existing free-text SOAP form, powered by the backend `GET /v1/codes/terms/suggest` endpoint.

## Approach

- Autocomplete is **assistive, not mandatory** — clinicians keep typing free text; suggestions surface standardized terms (SNOMED/ICD) as they go.
- It layers onto the existing SOAP form rather than replacing it, so the structured-by-body-system SOAP model (see the [PIMS architecture guide](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/guide/pims-architecture.md)) is unchanged.
- Improves downstream data quality (coded diagnoses enable comparison, AI pre-fill, and audit) without forcing structure on the clinician.

## Related

- [Frontend: PMS UI](Frontend-PMS-UI) · [FHIR and Interoperability](FHIR-and-Interoperability) · [Domain Glossary](Domain-Glossary)
