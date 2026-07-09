# Mobile: Tasks, Observations, Expenses

Care tasks, observation tools, and expense tracking for pet owners. Part of [Mobile Overview](Mobile-Overview).

## Tasks

`src/features/tasks/`:

- `taskSlice.ts` (`tasks`), `thunks.ts`, `selectors.ts`, `constants.ts`, `types.ts` (`TaskCategory`), hooks `useTaskFormState`, `useTaskFormSheets`.
- A rich bottom-sheet component set drives task creation: `TaskCard`, `AssignTaskBottomSheet`, `CalendarSyncBottomSheet`, `MedicationFormSection`, `DosageBottomSheet`, `MedicationFrequencyBottomSheet`, `MedicationTypeBottomSheet`, `TaskFrequencyBottomSheet`, `TaskTypeBottomSheet`, `TaskRecurringActionSheet`, `TaskSaveOptionsBottomSheet`, `TaskDeleteBottomSheet`, `ObservationalToolBottomSheet` (+ `observationalToolsStore.ts`), `ObservationalToolFormSection`, `CommonTaskFields`, `SimpleTaskFormSection`.
- Screens: `TasksMainScreen`, `TasksListScreen`, `AddTaskScreen`, `EditTaskScreen`, `TaskViewScreen`, `EmptyTasksScreen`, `ObservationalToolScreen`, `ObservationalToolPreviewScreen`. Stack: `TaskStackNavigator.tsx`.

## Observation tools

`src/features/observationalTools/` — no slice of its own; `services/observationToolService.ts` (`observationToolApi.list`, preloaded on login in `App.tsx`), `data.ts`, `types.ts` (`ObservationalToolBookingContext`). The observation screens live in the Tasks stack. These mirror the backend [observation-tool definitions](Backend-Tasks-Observations-Inventory).

## Expenses

`src/features/expenses/`:

- `expenseSlice.ts` (`expenses`), `thunks.ts`, `selectors.ts`, `services/expenseService.ts`, utils `expenseLabels.ts` + `status.ts`, hooks `useExpenseForm.ts` + `useExpensePayment.ts`.
- Components: `ExpenseCard/`, `ExpenseForm/`. Screens: `ExpensesMainScreen`, `AddExpenseScreen`, `EditExpenseScreen`, `ExpensePreviewScreen`, `ExpensesListScreen`. Stack: `ExpenseStackNavigator.tsx`.

## Related

- [Backend: Tasks, Observations, Inventory](Backend-Tasks-Observations-Inventory) · [Mobile: Companion, Co-Parent, Documents](Mobile-Companion-CoParent-Documents) · [Plans: Payments and Currency](Plans-Payments-and-Currency)
