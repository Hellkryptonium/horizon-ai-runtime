# Frontend Components

Scope: reusable component source under `apps/web/components/`.

| Source | Responsibility |
|---|---|
| `layout/DashboardLayout.tsx` | Authenticated dashboard navigation and shell |
| `public/Navbar.tsx`, `Footer.tsx`, `PublicShell.tsx` | Public-page framing and navigation |
| `public/ArchitectureDiagram.tsx` | Static architecture illustration |
| `public/SectionHeading.tsx`, `public/CodeBlock.tsx` | Public page text/code presentation |
| `ui/Primitives.tsx` | Shared page headers, buttons, badges, stat components |
| `ui/Card.tsx`, `Input.tsx`, `Table.tsx`, `CodeBlock.tsx` | Reusable form, table, card, and code UI |

These are React presentation components. Data fetching and mutations live in [`lib/query.ts`](../../../apps/web/lib/query.ts#L1) and [`lib/api/index.ts`](../../../apps/web/lib/api/index.ts#L1); page-level composition is under [`pages/`](../../../apps/web/pages/_app.tsx#L1). Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

Dependencies: React 18.3.1 and lucide-react 0.468.0 ([manifest](../../../apps/web/package.json#L11)). No component-specific tests are present. Related: [frontend index](../README.md), [client data layer](../data-layer.md).