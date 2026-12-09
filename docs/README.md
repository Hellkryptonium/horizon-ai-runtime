# Horizon AI Runtime Documentation

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`, audited 2026-12-09. Source links refer to that revision.

## Navigate

| Area | Scope |
|---|---|
| [Overview](overview/README.md) | Project goals and implementation status |
| [Architecture](architecture/README.md) | Process boundaries, flows, and state models |
| [Backend](backend/README.md) | Control-plane modules and service composition |
| [Frontend](frontend/README.md) | Next.js pages, components, and client data layer |
| [Worker](worker/README.md) | Worker process, protocol, hardware, and runtimes |
| [ML](ml/README.md) | Sentiment classification sample and model integration |
| [Database](database/README.md) | Drizzle schema, migrations, and table groups |
| [API](api/README.md) | HTTP and worker protocol reference |
| [Infrastructure](infrastructure/README.md) | Configuration, dependencies, and local topology |
| [Security](security/README.md) | Public-safe trust-boundary overview |
| [Testing](testing/README.md) | Test suites, scripts, and known gaps |
| [Benchmarks](benchmarks/README.md) | Performance evidence and measurement status |
| [Guides](guides/README.md) | Local development and MVP demonstrations |
| [Project](project/README.md) | Implementation tracking and non-sensitive engineering debt |
| [Assets](assets/README.md) | Documentation diagrams and static assets |

## Repository Shape

```text
apps/control-plane/  Express API, Drizzle schema/migrations, scripts, tests
apps/web/            Next.js Pages Router, components, client data hooks
workers/agent/       TypeScript worker, protocol, hardware, runtimes, tests
docker/ml-sentiment/ FastAPI sentiment sample and Docker build context
docs/                Component-oriented engineering documentation
```

The three JavaScript packages have separate npm manifests and lockfiles. The tracked repository has no root workspace manifest, `packages/`, CI workflow, or application deployment manifest. The source layout is summarized in [project overview](overview/project-overview.md).

## Conventions

**Verified** describes code/configuration at the source baseline. **Partial** describes an integrated but incomplete path. **Simulated** describes UI demo data. **Planned** describes intent not implemented. Mermaid diagrams show current behavior; disconnected or absent components are labeled. Security-sensitive review findings and credential-storage implementation details are not part of this public documentation.

## Verification

At audit time the control-plane suite passed 80 tests and the worker suite passed 43 tests. The web package has no test script. Links and diagrams should be revalidated when the source baseline changes.