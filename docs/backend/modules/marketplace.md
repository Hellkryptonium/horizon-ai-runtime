# Marketplace Module

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope and Source Structure

Implements provider/requester worker connection requests and deployment requests.

| File under `apps/control-plane/src/modules/marketplace/` | Responsibility |
|---|---|
| `marketplace.routes.ts` | Session router and endpoint registration |
| `marketplace.controller.ts` | Zod validation and HTTP/domain error translation |
| `marketplace.service.ts` | Availability checks, decisions, expiry policy, deployment delegation |
| `marketplace.repository.ts` | Drizzle reads, inserts, updates, expiry sweeps |

## API and Functions

Session router paths are `/api/marketplace/workers`, `/connections` (GET/POST), `/connections/:requestId/decision`, `/deployment-requests` (GET/POST), and `/deployment-requests/:requestId/decision` ([routes](../../../apps/control-plane/src/modules/marketplace/marketplace.routes.ts#L18)). Bodies use UUIDs; decisions are `ACCEPTED`, `REJECTED`, or `CANCELLED`; optional request name is 1–255 chars ([controller schemas](../../../apps/control-plane/src/modules/marketplace/marketplace.controller.ts#L6)).

`MarketplaceService` operations: list available workers/requests; create and decide connection requests; create and decide deployment requests. Requests expire after 24 hours. Provider approval delegates to `DeploymentService.createDeployment` with requester ownership and provider worker ownership ([service](../../../apps/control-plane/src/modules/marketplace/marketplace.service.ts#L18), [approval](../../../apps/control-plane/src/modules/marketplace/marketplace.service.ts#L88)).

| Signature | Return | Side effect/edge behavior |
|---|---|---|
| `listAvailableWorkers(userId)` | Promise of available-worker query results | Repository query |
| `listConnectionRequests(userId): Promise<ConnectionRequest[]>` | Requests involving the user | Runs expiry sweep before listing |
| `createConnectionRequest(userId, workerId, now?): Promise<ConnectionRequest>` | REQUESTED request | Requires an online, provider-owned worker; expiry defaults to 24h |
| `decideConnectionRequest(id, userId, decision, now?): Promise<ConnectionRequest \| undefined>` | Updated request or undefined | Requester may cancel; provider may accept/reject |
| `createDeploymentRequest(userId, input, now?): Promise<DeploymentRequest>` | REQUESTED request | Requires accepted connection and existing model/worker |
| `decideDeploymentRequest(id, userId, decision, now?): Promise<DeploymentRequest \| undefined>` | Updated request or undefined | Provider acceptance delegates deployment creation; failure marks request FAILED |
| `listDeploymentRequests(userId): Promise<DeploymentRequest[]>` | Requests involving the user | Runs expiry sweep before listing |

## Persistence, Errors, Tests

Repository reads worker/user rows and persists connection/deployment request status, response time, and expiry ([repository](../../../apps/control-plane/src/modules/marketplace/marketplace.repository.ts#L26)). Errors include unavailable worker, closed request, forbidden decision, missing request, and required connection; controller maps them to 4xx responses.

Uses shared Express, Zod, Drizzle, worker/model/deployment services. No external API. No marketplace-specific test file was found. Approval has multiple persistence/deployment operations; transaction/concurrency behavior is not covered.

Related: [deployments](deployments.md), [database](../../database/README.md), [API](../../api/README.md), [technical debt](../../project/technical-debt.md).