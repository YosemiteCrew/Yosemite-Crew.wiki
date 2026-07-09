# Frontend: Auth and Session

Client-side authentication on **Amazon Cognito**, route protection, and org-scoped session hydration. Architecture context: [Authentication and Identity](Authentication-and-Identity). Part of [Frontend Overview](Frontend-Overview).

## Client-only Cognito

Auth runs in the browser via `amazon-cognito-identity-js` (no SuperTokens in the frontend). **`src/app/stores/authStore.ts`** builds a `CognitoUserPool` from `NEXT_PUBLIC_COGNITO_USERPOOLID` / `NEXT_PUBLIC_COGNITO_CLIENTID` and exposes `signUp`, `confirmSignUp`, `resendCode`, `signIn`, `checkSession`, `refreshSession`, `getValidSession`, `signout`, `forgotPassword`, `resetPassword`, `loadUserAttributes`. The status union is `'idle' | 'checking' | 'authenticated' | 'unauthenticated' | 'signin-authenticated'`; the role is parsed from `custom:role` in the ID token; in-flight session promises are deduped and a token-freshness buffer avoids using near-expired tokens.

Sign-out goes through `src/app/hooks/useAuth.ts` (`hardSignOut` → `signout` + `clearSessionScopedStores` + clears loaders).

## Route protection

Auth is **not** enforced at the edge (Cognito tokens live in `localStorage`), so protection is client-side. This is UX only: the **backend independently validates the Cognito JWT on every request and enforces org-scoped RBAC server-side**, so bypassing a client guard yields an empty UI shell, not data access.

- **`ProtectedRoute`** (`src/app/ui/layout/guards/ProtectedRoute.tsx`) redirects unauthenticated users to `/signin?next=…`, writes a `yc_auth_passed` flag, and has a `NEXT_PUBLIC_DISABLE_AUTH_GUARD` localhost bypass.
- **`DevRouteGuard`** requires `role === 'developer'` for `/developers*`, else redirects to `/developers/signin`.
- **`SessionInitializer`** (`src/app/ui/layout/SessionInitializer.tsx`) runs `checkSession()` on mount and, when the primary org changes, hydrates all org-scoped stores with `Promise.allSettled([...loadX({silent:true})])`.

## Auth UI

`features/auth/pages/` — `SignIn`, `SignUp`, `ForgotPassword` (each a component + a `*Page` wrapper), shared `AuthPages.css`; OTP via `ui/overlays/OtpModal`. Route pages: `(public)/signin`, `(public)/signup`, `(public)/forgot-password`, and `(public)/developers/signin` (reuses `SignIn` with `isDeveloper`, `redirectPath="/developers/home"`).

Related helpers: `lib/postAuthRedirect.ts`, `lib/routePermissions.ts`, `lib/permissions.ts`, `hooks/usePermissions.ts`, `lib/resetSessionStores.ts`.

## Note on the migration

The provider-neutral [SuperTokens migration](ADR-0003-Auth-Boundary-SuperTokens) and passkeys/MFA ([Plans: Authentication](Plans-Authentication)) will change this client auth path; today the web app is Cognito-only on the client, with SuperTokens handling web session + MFA on the backend.

## Related

- [Authentication and Identity](Authentication-and-Identity) · [Plans: Authentication](Plans-Authentication) · [Frontend Overview](Frontend-Overview) · [Backend: Users, RBAC, Dashboard](Backend-Users-RBAC-Dashboard)
