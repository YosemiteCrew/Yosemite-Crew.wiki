# Plans: PMS Documents

> **Canonical source:** [`pms-document-backend-guide.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/pms-document-backend-guide.md)

A focused backend patch: forward the newly captured document fields — **`visitType`**, **`issuingBusinessName`**, **`issueDate`** — through the PMS document-create path into `DocumentService.create`.

## The problem

These fields are captured in the UI but currently **dropped** before persistence, so documents lose metadata that downstream views and exports need. The fix threads them through the create path end to end.

## Related

- [Backend: Forms, E-Sign, Documents](Backend-Forms-ESign-Documents)
