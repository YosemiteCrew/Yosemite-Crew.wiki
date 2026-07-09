# Plans: Support Chat

A support channel connecting PMS-web and mobile users to Superadmin support, built on the same **Stream Chat** infrastructure already used for appointment/org chat — via a dedicated `SUPPORT` session type scoped per requester + organization, without breaking existing chat flows.

## Backend: the SUPPORT session type

> **Canonical source:** [`backend-support-chat-engineering-guide.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/backend-support-chat-engineering-guide.md)

Introduces a reusable Stream Chat **`SUPPORT`** session type that lets PMS and mobile users message Superadmin support while preserving org context — reusing the existing Stream app/backend rather than a parallel system, and leaving appointment/org chat untouched.

## Client surfaces (PMS web + mobile)

> **Canonical source:** [`pms-mobile-support-chat-guide.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/pms-mobile-support-chat-guide.md)

Adds a Support Chat surface in **both** the PMS web chat and the mobile account/settings area, reusing Stream infrastructure and scoping each session per requester + organization.

## Superadmin side (standalone app)

> **Canonical source:** [`superadmin-support-chat-from-scratch-guide.md`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/docs/plans/superadmin-support-chat-from-scratch-guide.md)

Builds a standalone Superadmin support experience on the same Stream app/backend APIs, with a support **queue** scoped by requester + organization and an open → reply → resolve → reopen lifecycle. See [SuperAdmin](SuperAdmin).

## Related

- Note: this is distinct from the **PIMS colleague-messaging** work ([#1674](https://github.com/YosemiteCrew/Yosemite-Crew/issues/1674)) — improving the clinic-facing chat UI and messaging across the network. See [Roadmap](Roadmap).
- [Backend: Realtime, Chat, Jobs](Backend-Realtime-Chat-Jobs) · [SuperAdmin](SuperAdmin)
