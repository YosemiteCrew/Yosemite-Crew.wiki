# Frontend: PMS UI

The core practice-management surfaces — the **appointment calendar/board**, the **clinical workspace** (SOAP, diagnostics, treatment, invoice), and the **dashboard**. Part of [Frontend Overview](Frontend-Overview).

## Appointments calendar & board

`features/appointments/`:

- **Calendar** — `components/Calendar/` (`AppointmentCalendar.tsx`, `TaskCalendar.tsx`, `common/UserCalendar.tsx`) plus layout/interaction helpers (`calendarLayout.ts`, `calendarDrop.ts`, `useCalendarSlots.ts`, `useCalendarNow.ts`).
- **Board** — `components/AppointmentBoard.tsx`; list page `pages/Appointments/index.tsx` with `Sections/` modals (`AddAppointment`, `AddAppointmentCentralModal`, `AppointmentInfo`, `ChangeRoom`, `ChangeStatus`, `Reschedule`, `ViewAppointmentOverviewModal`).
- Stores `appointmentStore.ts` + `availabilityStore.ts`; service `services/appointmentService.ts`; the large form hook `hooks/useAppointmentForm.ts`. Route `(app)/appointments/page.tsx`.

## The clinical workspace (SOAP → invoice)

`features/appointments/pages/AppointmentWorkspace/` is the vet's per-visit cockpit — a stepper across **SOAP → Diagnostics → Treatment → Invoice → Summary**:

- `index.tsx`, `WorkspaceRoute.tsx`, `WorkspaceStepper.tsx`, `WorkspaceHeader.tsx`, `WorkspaceMetaBar.tsx`, `CompanionContextCard.tsx`.
- `steps/` — `SoapStep.tsx`, `DiagnosticsStep.tsx`, `TreatmentStep.tsx`, `InvoiceStep.tsx`, `SummaryStep.tsx`.
- Rich components: `PrescriptionEditor`, `ServicesPackagesEditor`, `SoapNotesList`, `InpatientSchedule`, `TotalBillContainer`, `RxBadge`, `StockHealthPill`.
- Backed by the largest store, `stores/appointmentWorkspaceStore.ts`. Routes `(app)/appointments/[appointmentId]/workspace/` and the IDEXX integration `(app)/appointments/idexx-workspace/`.

## Dashboard

`features/dashboard/pages/Dashboard.tsx` + `hooks/useDashboardAnalytics.ts` + `services/dashboardService.ts`; route `(app)/dashboard/page.tsx`. Overview stats also live in `features/overview/`. Charts render via `ui/widgets/DynamicChart` (Recharts).

## Rooms / in-patient

`stores/roomStore.ts` + `features/organization/services/roomService.ts` + `hooks/useRooms.ts` + `ui/cards/RoomCard` back the in-patient/room views, mirroring the [backend rooms/occupancy model](Backend-Appointments-and-Scheduling).

## Notable

- **Companion terminology is org-configurable** — `useCompanionTerminologyText` / `lib/companionTerminology.ts` and a `MutationObserver`-based rewriter in `SessionInitializer` swap wording (e.g. "companion" vs "patient") per org.
- The workspace is where most clinical subsystems converge (SOAP, prescriptions, services, labs, billing), so it's the densest surface in the app.

## Related

- [Backend: Appointments and Scheduling](Backend-Appointments-and-Scheduling) · [Frontend: Finance, Companions, Tasks](Frontend-Finance-Companions-Tasks) · [Frontend: Inventory and Forms](Frontend-Inventory-and-Forms) · [Plans: Clinical Terms / SOAP](Plans-Clinical-Terms-SOAP)
