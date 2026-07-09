# Frontend: Finance, Companions, Tasks

Billing/invoices/payments UI, companion profiles + medical history, and the task board. Part of [Frontend Overview](Frontend-Overview).

## Finance / billing / payments

- Page `features/finance/pages/Finance/index.tsx` + `Sections/InvoiceInfo.tsx`.
- Billing services `features/billing/services/` (`invoiceService.ts`, `billingService.ts`, `stripeService.ts`) + `StripeSettingsButton.tsx`.
- **Stripe Connect onboarding** — route `(app)/stripe-onboarding/` using `@stripe/connect-js` + `@stripe/react-connect-js`, hook `hooks/useStripeOnboarding.ts`; public `(public)/payment-status` and `(public)/success`.
- Stores `stores/invoiceStore.ts`, `subscriptionStore.ts`; hooks `useInvoices.ts`, `useBilling.ts`; `ui/cards/InvoiceCard`, `ui/tables/InvoiceTable`. Route `(app)/finance/page.tsx`. Backend: [Billing, Invoices, Subscriptions](Backend-Billing-Invoices-Subscriptions).

## Companions (profiles & history)

- `features/companions/` — page `pages/Companions/Companions.tsx` (+ `BookAppointment`, `AddTask`, `ChangeStatus`), `components/AddCompanion/`, `CompanionInfo.tsx`, and `Sections/` (`Core`, `Companion`, `Parent`, `Documents`, `History`, `AddAppointment`, `AddTask`). Services `companionService.ts`, `companionDocumentService.ts`, `codeEntriesService.ts`.
- **Patient history** — `features/companionHistory/`: `pages/CompanionHistoryPage.tsx`, components `CompanionHistoryTimeline`, `HistoryEntryCard`, `HistoryFilters`, `HistoryDocumentUpload`, `HistoryEmptyState`; service `companionHistoryService.ts`. This is the frontend of the [Companion & Clinical History plans](Plans-Companion-and-Clinical-History).
- Stores `companionStore.ts` + `parentStore.ts`; hooks `useCompanion.ts`, `useCompanionTerminologyText.ts`. Routes `(app)/companions/` and `(app)/companions/history/`.

## Tasks board

- `features/tasks/` — `components/TaskBoard.tsx`, `TaskFormBody.tsx`, `TaskFormFields.tsx`, `RecurrenceScopeModal.tsx`; page `pages/Tasks/index.tsx` + `Sections/` (`AddTask`, `ChangeStatus`, `Reschedule`, `TaskInfo`); `constants/taskTaxonomy.ts`; services `taskService.ts`, `fhirTaskService.ts`.
- Store `stores/taskStore.ts`; hooks `useTask.ts`, `useTaskForm.ts`, `useBoardDragScroll.ts`; `ui/cards/TaskCard`, `ui/primitives/BoardScopeToggle`. Route `(app)/tasks/page.tsx`. Backend: [Tasks, Observations, Inventory](Backend-Tasks-Observations-Inventory).

## Related

- [Backend: Billing](Backend-Billing-Invoices-Subscriptions) · [Plans: Companion & Clinical History](Plans-Companion-and-Clinical-History) · [Plans: Payments and Currency](Plans-Payments-and-Currency)
