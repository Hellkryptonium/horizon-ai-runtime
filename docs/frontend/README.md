# Frontend

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`, audited 2026-12-09.

## Scope

The frontend is `apps/web`: Next.js Pages Router, React, React Query, a cookie-aware HTTP client, UI components, and CSS. It does not connect to PostgreSQL directly.

## Source Directory Map

| Directory/files | Responsibilities |
|---|---|
| `pages/_app.tsx` | Query client, public-page routing, session gate, global styles |
| `pages/index.tsx`, `developer.tsx`, `services.tsx`, `help.tsx`, `404.tsx` | Public/product/help pages |
| `pages/login.tsx`, `register.tsx` | Account forms |
| `pages/dashboard.tsx`, `operations.tsx`, `credits.tsx`, `settings.tsx`, `requests.tsx`, `marketplace.tsx` | Dashboard and operations workflows |
| `pages/models/index.tsx`, `workers/index.tsx`, `workers/connect.tsx` | Model and worker management |
| `pages/deploy.tsx`, `deployments/index.tsx`, `deployments/[id].tsx`, `deployments/[id]/playground.tsx` | Deployment creation, details, inference playground |
| `pages/privacy.tsx`, `terms.tsx`, `cookies.tsx` | Public policy pages |
| `components/layout/DashboardLayout.tsx` | Authenticated dashboard shell/navigation |
| `components/public/*` | `Navbar`, `Footer`, `PublicShell`, `ArchitectureDiagram`, `SectionHeading`, `CodeBlock` |
| `components/ui/*` | `Primitives`, `Card`, `Input`, `Table`, `CodeBlock` |
| `lib/api/*` | HTTP client, auth/config helpers, application API functions |
| `lib/query.ts`, `lib/types.ts` | React Query hooks and frontend view/domain types |
| `stores/deploymentWizardStore.ts` | Zustand wizard state |
| `styles/globals.css`, `styles/public.css` | Dashboard and public styling |
| `public/logo.png`, `public/robots.txt`, `public/sitemap.xml` | Static web assets/indexing |
| `next.config.mjs`, `tsconfig.json`, `.env.example`, package manifests/lockfile | Build, typecheck, and client configuration |

The tracked Pages Router files are exactly: `_app.tsx`, `404.tsx`, `cookies.tsx`, `credits.tsx`, `dashboard.tsx`, `deploy.tsx`, `developer.tsx`, `help.tsx`, `index.tsx`, `login.tsx`, `marketplace.tsx`, `operations.tsx`, `privacy.tsx`, `register.tsx`, `requests.tsx`, `services.tsx`, `settings.tsx`, `terms.tsx`, `deployments/index.tsx`, `deployments/[id].tsx`, `deployments/[id]/playground.tsx`, `models/index.tsx`, `workers/index.tsx`, and `workers/connect.tsx`.

Line-level entry points: [app](../../apps/web/pages/_app.tsx#L1), [API client](../../apps/web/lib/api/client.ts#L1), [API functions](../../apps/web/lib/api/index.ts#L1), [query hooks](../../apps/web/lib/query.ts#L1).

## Data and Authentication

`apiRequest<T>(path, init?)` calls `${controlPlaneUrl}${path}`, includes browser credentials, parses JSON, and throws `ApiError(status, code, message)` for failures ([client](../../apps/web/lib/api/client.ts#L1)). Application API functions group auth, workers, models, deployments, marketplace, keys, and inference ([API module](../../apps/web/lib/api/index.ts#L1)). React Query hooks wrap reads/mutations and invalidate relevant query keys ([hooks](../../apps/web/lib/query.ts#L7)).

The global app creates one `QueryClient`; private pages are wrapped in `AuthGate`, which calls the current-user endpoint and redirects on 401 ([`_app.tsx`](../../apps/web/pages/_app.tsx#L11)). Web configuration name: `NEXT_PUBLIC_CONTROL_PLANE_URL`; no value is copied here ([client](../../apps/web/lib/api/client.ts#L1)).

## Dependencies, Errors, Tests

Installed versions: Next 14.2.21, React/React DOM 18.3.1, TanStack Query 5.104.0, React Hook Form 7.89.0, Zustand 5.0.15, lucide-react 0.468.0; TypeScript 5.9.3 ([manifest](../../apps/web/package.json#L1)). There is no frontend test script or frontend test file in the tracked tree. Available scripts are dev/build/start/typecheck.

Limitations: no server-side API proxy, UI state is not a persistence layer, credits are simulated, and some client error handling is local to pages. Related: [components](components/README.md), [client data layer](data-layer.md), [API](../api/README.md), [testing](../testing/README.md).