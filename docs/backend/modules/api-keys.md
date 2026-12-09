# API Keys Module

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Source Structure

Manages user-facing API-key lifecycle and authenticates API-key requests. Files under `apps/control-plane/src/modules/api-keys/`:

| File | Responsibility |
|---|---|
| `api-keys.routes.ts` | Router and session middleware composition |
| `api-keys.controller.ts` | HTTP response/status mapping |
| `api-keys.service.ts` | Key creation, listing, revocation, authentication |
| `api-keys.repository.ts` | Drizzle persistence operations |
| `api-keys.middleware.ts` | Bearer-key request authentication |
| `api-keys.routes.test.ts` | Route behavior tests |

## API and Functions

Routes: `GET /api/keys`, `POST /api/keys`, `DELETE /api/keys/:keyId` ([router](../../../apps/control-plane/src/modules/api-keys/api-keys.routes.ts#L8)). Create body accepts `name` (trimmed, 1–100 chars) and optional ISO datetime `expiresAt`; success returns public key metadata and the newly generated key once ([schema/service](../../../apps/control-plane/src/modules/api-keys/api-keys.service.ts#L7), [controller](../../../apps/control-plane/src/modules/api-keys/api-keys.controller.ts#L16)). List returns key metadata; revoke returns 204 or 404.

| Function | Inputs → result | Side effects/errors |
|---|---|---|
| `ApiKeyService.create(userId, input)` | User ID and validated name/expiry → public metadata plus one-time key | Creates DB row; invalid input is controller 400 |
| `list(userId)` | User ID → public metadata array | DB read; revoked rows omitted by repository |
| `revoke(id, userId)` | Key and owner IDs → void | DB update; throws `ApiKeyNotFoundError` if absent |
| `authenticate(token)` | Bearer value → safe user or `undefined` | DB lookup and asynchronous last-used update |
| `requireApiKey(service)` | Express request → sets authenticated user or returns 401 | Middleware uses `Authorization: Bearer ...` |

Source signatures and service behavior: [service](../../../apps/control-plane/src/modules/api-keys/api-keys.service.ts#L14), [repository](../../../apps/control-plane/src/modules/api-keys/api-keys.repository.ts#L12), [middleware](../../../apps/control-plane/src/modules/api-keys/api-keys.middleware.ts#L5).

## Dependencies, Persistence, Errors, Tests

Uses shared Express, Zod, Drizzle, and PostgreSQL stack ([backend index](../README.md)). Database interaction is limited to create/list/validity lookup/touch/revoke; key table details are in [database tables](../../database/tables/access-and-identity.md). The module does not call external services.

Errors: malformed create body → 400; invalid/missing bearer credential → 401; missing owned key on revoke → 404; unexpected repository errors go to the common error handler. Existing coverage: [api-keys.routes.test.ts](../../../apps/control-plane/src/modules/api-keys/api-keys.routes.test.ts). No API-key-specific load test exists. Permission-scope semantics are not described here; see the implementation-status matrix for non-security behavior gaps.

Related: [API](../../api/README.md), [auth module](auth.md), [testing](../../testing/README.md).