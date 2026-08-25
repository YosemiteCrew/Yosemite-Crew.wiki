# ActivityPub Federation

Clinic-to-clinic federation over the **ActivityPub** protocol: verified clinics on any Yosemite Crew instance can discover each other in a network directory, follow peers, exchange patient referrals, and broadcast to followers - without a central hub. The subsystem landed in 2026-08 and lives entirely behind the backend API; the code is canonical, this page is the map.

## The landed surface

| Area | What is there | Where |
|------|---------------|-------|
| Protocol services | Actor management, follow/accept/reject, referrals, notes, announces, outbox/directory | [`activitypub.service.ts`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/backend/src/services/activitypub.service.ts) |
| HTTP endpoints | WebFinger + actor documents, inbox/shared-inbox, outbox, and authenticated `/manage/*` routes (follows, referrals, directory listing) | [`activitypub.router.ts`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/backend/src/routers/activitypub.router.ts) · [`activitypub.controller.ts`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/backend/src/controllers/web/activitypub.controller.ts) |
| HTTP signatures | Per-actor RSA keys (private keys stored encrypted); requests signed on delivery and signature + body digest verified on receipt | [`activitypub-crypto.service.ts`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/backend/src/services/activitypub-crypto.service.ts) · [`http-signature.ts`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/backend/src/utils/http-signature.ts) |
| Async delivery | Inbound and outbound activities are processed through BullMQ queues and workers | [`ap-delivery.queue.ts`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/backend/src/queues/ap-delivery.queue.ts) · [`ap-inbox.service.ts`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/backend/src/services/ap-inbox.service.ts) |
| Data model | `APActor`, `APFollower`, `APFollowing`, `APRemoteActor`, `APActivity`, `APReferral` in the Prisma schema; the migration enables row-level security on every table it creates | [`schema.prisma`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/packages/database/prisma/schema.prisma) · [migration](https://github.com/YosemiteCrew/Yosemite-Crew/tree/main/packages/database/prisma/migrations/20260820100000_activitypub_federation) |
| Frontend | Network directory at `/network` plus a federation section in Settings (directory listing toggle) | [`features/federation/`](https://github.com/YosemiteCrew/Yosemite-Crew/tree/main/apps/frontend/src/app/features/federation) · [`FederationSection.tsx`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/frontend/src/app/features/settings/pages/Settings/Sections/FederationSection.tsx) |

## Trust model

- **Only verified organisations federate.** `Organization.isVerified` is derived from an active Stripe Connect account (able to accept payments) plus at least one compliance certificate; a manual override by the platform always wins ([`organization-verification.service.ts`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/backend/src/services/organization-verification.service.ts)). An organisation must be verified before it can be listed in the federation directory.
- **Instances are license-gated.** Every outbound activity requires a valid federation license token for the instance ([`ap-license.service.ts`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/backend/src/services/ap-license.service.ts)).
- **Referrals require an accepted link.** A clinic must follow a peer and be accepted before referrals can flow; inbound referral payloads are Zod-validated rather than trusted.

## Security posture

- **SSRF and DNS-rebinding defences on every outbound fetch.** [`ap-url-guard.ts`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/backend/src/utils/ap-url-guard.ts) requires https, rejects hosts resolving to loopback/private/link-local/metadata/CGNAT and equivalent IPv6 ranges (including v4-mapped and NAT64 forms), and a shared HTTPS agent re-validates the resolved IP **at socket-connect time**, closing the window where a host resolves publicly during validation but internally at connection.
- **Directed activities stay private.** The unauthenticated outbox serves only publicly addressed activities; referral Offers carry clinical context and are never exposed there.
- **Agent-to-agent task protocol.** A `yc:AgentTask` extension (an Offer-wrapped task object) lets instances query each other programmatically; v1 is limited to read-only capability and availability queries ([`activitypub-builder.ts`](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/apps/backend/src/utils/activitypub-builder.ts)).

## Related

- [Architecture Overview](Architecture-Overview) · [Backend Overview](Backend-Overview) · [Security](Security) · [Multi-Tenancy and RBAC](Multi-Tenancy-and-RBAC)
