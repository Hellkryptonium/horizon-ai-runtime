# Auth Module

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Source Structure

Provides account registration/login, current-user lookup, logout, and account update/deletion. Under `apps/control-plane/src/modules/auth/`:

| File | Responsibility |
|---|---|
| `auth.routes.ts` | Route registration and protected account mutations |
| `auth.controller.ts` | Input validation, cookie response, HTTP errors |
| `auth.service.ts` | Account/session business operations and safe-user projection |
| `auth.repository.ts` | Account/session persistence interface and Drizzle adapter |
| `auth.cookies.ts` | Session-cookie read/set/clear helpers |
| `auth.types.ts` | Safe user and persistence record types |
| `password.ts` | Password verification helper interface |
| `auth.routes.test.ts` | Route-level tests |

## API and Functions

Routes in [auth.routes.ts](../../../apps/control-plane/src/modules/auth/auth.routes.ts#L8): `POST /api/auth/register`, `POST /login`, `GET /me`, `POST /logout`, `PATCH /me`, `DELETE /me`. Account update/delete use the session middleware. Register accepts name, email, password; login accepts email/password; update accepts name/email ([schemas](../../../apps/control-plane/src/modules/auth/auth.service.ts#L8)). Success returns a safe user projection; account deletion returns 204.

| Function | Inputs → result | Side effects/errors |
|---|---|---|
| `register(input)` | Validated account data → `{ user, token }` | Creates account and session; duplicate email is domain error |
| `login(input)` | Email/password → `{ user, token }` | Validates account; generic invalid-credentials error |
| `getUserForToken(token, now?)` | Session input and optional clock → safe user or undefined | Reads current session validity |
| `logout(token?)` | Optional session input → void | Invalidates session if supplied |
| `updateAccount(userId, input)` | Account ID and validated name/email → safe user or undefined | Updates account; duplicate email error |
| `deleteAccount(userId)` | Account ID → repository promise | Cascades according to DB schema |

Service/repository/controller references: [service](../../../apps/control-plane/src/modules/auth/auth.service.ts#L20), [repository contract](../../../apps/control-plane/src/modules/auth/auth.repository.ts#L9), [controller](../../../apps/control-plane/src/modules/auth/auth.controller.ts#L9). Secret values and storage implementation details are intentionally excluded.

## Dependencies, Persistence, Errors, Tests

Uses shared Express, Zod, Node crypto, and Drizzle stack ([backend](../README.md)). Persists account and session lifecycle through the auth repository; no external service integration. Cookie behavior is composed in [auth.cookies.ts](../../../apps/control-plane/src/modules/auth/auth.cookies.ts#L3), without documenting secret material.

Malformed registration/login/update data maps to 400; duplicate email to 409; invalid login/session to 401; unexpected errors use shared error handling. Tests: [auth routes](../../../apps/control-plane/src/modules/auth/auth.routes.test.ts), [auth middleware](../../../apps/control-plane/src/middleware/auth.test.ts). No frontend auth integration tests exist.

Related: [API](../../api/README.md), [API keys](api-keys.md), [trust boundaries](../../security/trust-boundaries.md).