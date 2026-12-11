<div align="center">
  <img src="apps/web/public/logo.png" alt="Horizon" width="72" height="72">
  <h1>Horizon AI Runtime</h1>
  <p><strong>Distributed AI Compute, Powered by Everyone.</strong></p>
  <p>A TypeScript control plane and installable worker agent for managing model deployments and inference across trusted, heterogeneous machines.</p>
  <p>
    <a href="https://horizonruntimeai.tech/">Live demo</a> ·
    <a href="https://youtu.be/3YVfK_uPvJU">Video demonstration</a> ·
    <a href="docs/README.md">Documentation</a>
  </p>
</div>

<!-- Replace with the real dashboard capture: docs/assets/screenshots/frontend/dashboard.webp -->
<p align="center">
  <img src="docs/assets/screenshots/dashboard.png" alt="Dashboard screenshot placeholder" width="100%">
</p>

## Overview

AI inference infrastructure can be costly to rent and difficult to operate, while capable workstations and lab machines often sit underused. Horizon explores a practical alternative for trusted teams: coordinate the hardware they already control through a shared management layer.

An installable worker agent enrolls machines and reports their resources to a centralized Express/TypeScript control plane. The control plane manages worker and model metadata, deployments, and inference requests over HTTP and persistent WebSocket connections, with PostgreSQL persistence through Drizzle.

## Capabilities

| Capability | Status | Notes |
|---|---|---|
| Worker enrollment and hardware discovery | Partial | Enrollment and resource reporting are implemented; GPU discovery is platform-limited. |
| Resource-aware worker selection | Standalone | Deterministic scheduler endpoint exists, but deployment creation requires an explicitly selected worker. |
| Persistent worker communication | Implemented | WebSocket commands and heartbeats; connection state is process-local. |
| Model catalog and deployments | Partial | Catalog and explicit-worker deployment flows exist; lifecycle paths are not fully unified. |
| Ollama inference | Implemented | Worker runtime adapter supports non-streaming inference with an available local model. |
| Docker FastAPI integration | Partial | Adapter calls an existing FastAPI endpoint; it does not orchestrate container lifecycle. |
| Compute marketplace | Implemented | Connection requests and provider-approved deployment requests. |
| API-key inference | Implemented | API keys authorize inference endpoints. |
| Inference request and usage tracking | Partial | Requests and estimated usage are persisted; the queue itself is in-memory. |

## Architecture

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui', 'lineColor': '#6e7781', 'primaryColor': '#f6f8fa', 'primaryBorderColor': '#57606a', 'secondaryColor': '#ffffff', 'tertiaryColor': '#f6f8fa'}}}%%
flowchart LR
  subgraph clients[Clients]
    dashboard[Web dashboard]
    apiClients[External API clients]
  end

  subgraph controlPlane[Control plane · Express / TypeScript]
    direction TB
    api[HTTP API and authentication]
    workers[Worker registry]
    models[Model catalog]
    deployments[Deployment manager]
    inference[Inference queue]
    scheduler[Scheduler API<br/>standalone]
    api --> workers
    api --> models
    api --> deployments
    deployments --> inference
    scheduler -. not used by deployment creation .-> deployments
  end

  subgraph persistence[Persistence]
    postgres[(PostgreSQL<br/>Drizzle ORM)]
  end

  subgraph compute[Participating machines]
    direction TB
    agentA[Worker agent A]
    agentB[Worker agent B]
    ollama[Ollama runtime]
    fastapi[Existing Docker FastAPI service]
    agentA --> ollama
    agentB --> fastapi
  end

  dashboard -->|HTTPS| api
  apiClients -->|HTTPS · API key| api
  controlPlane --> postgres
  workers <-->|HTTPS and WebSocket| agentA
  workers <-->|HTTPS and WebSocket| agentB

  classDef client fill:#ffffff,stroke:#6e7781,color:#24292f
  classDef service fill:#f6f8fa,stroke:#57606a,color:#24292f
  classDef data fill:#ffffff,stroke:#57606a,color:#24292f
  class dashboard,apiClients client
  class api,workers,models,deployments,inference,scheduler,agentA,agentB,ollama,fastapi service
  class postgres data
```

The scheduler is a separate resource-selection API, not an automatic deployment-placement path. The inference queue is process-local. The diagram does not imply durable queuing, automatic failover, distributed model parallelism, or automated Docker orchestration.

## Product Screenshots

<!-- Replace each shared placeholder with the real screenshot at the path named in its comment. -->
<table>
  <thead>
    <tr><th scope="col">Dashboard</th><th scope="col">Worker management</th></tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><!-- docs/assets/screenshots/frontend/dashboard.webp --><img src="docs/assets/screenshots/dashboard2.png" alt="Dashboard screenshot placeholder" width="100%"></td>
      <td align="center"><!-- docs/assets/screenshots/frontend/workers.webp --><img src="docs/assets/screenshots/workermanagement.png" alt="Worker management screenshot placeholder" width="100%"></td>
    </tr>
    <tr><th scope="col">Model catalog</th><th scope="col">Deployment wizard</th></tr>
    <tr>
      <td align="center"><!-- docs/assets/screenshots/frontend/models.webp --><img src="docs/assets/screenshots/modelcatalog.png" alt="Model catalog screenshot placeholder" width="100%"></td>
      <td align="center"><!-- docs/assets/screenshots/frontend/deployment.webp --><img src="docs/assets/screenshots/deployment.png" alt="Deployment wizard screenshot placeholder" width="100%"></td>
    </tr>
    <tr><th scope="col">Inference playground</th><th scope="col">Marketplace</th></tr>
    <tr>
      <td align="center"><!-- docs/assets/screenshots/frontend/inference.webp --><img src="docs/assets/screenshots/playground.png" alt="Inference playground screenshot placeholder" width="100%"></td>
      <td align="center"><!-- docs/assets/screenshots/frontend/marketplace.webp --><img src="docs/assets/screenshots/marketplace.png" alt="Marketplace screenshot placeholder" width="100%"></td>
    </tr>
    <tr><th scope="col">Operations</th><th scope="col">Worker terminal</th></tr>
    <tr>
      <td align="center"><!-- docs/assets/screenshots/frontend/operations.webp --><img src="docs/assets/screenshots/operations.png" alt="Operations screenshot placeholder" width="100%"></td>
      <td align="center"><!-- docs/assets/screenshots/worker/terminal.webp --><img src="docs/assets/screenshots/workerterminal.png" alt="Worker terminal screenshot placeholder" width="100%"></td>
    </tr>
  </tbody>
</table>

## Engineering Highlights

| Measure | Verified value |
|---|---:|
| Control-plane modules | 9 |
| PostgreSQL tables | 12 |
| Drizzle SQL migrations | 14 |
| Automated tests passing | 123 (80 control plane, 43 worker) |

The control plane is a modular monolith with route, controller, service, and repository boundaries. The worker uses a runtime-adapter interface for Ollama and Docker FastAPI. The scheduler uses deterministic resource matching, while worker lifecycle and WebSocket connection management remain process-local. PostgreSQL relationships and migrations are defined with Drizzle. Tests use Vitest/Supertest for the control plane and Node's test runner for the worker; the web package has no test script.

## Technology

| Area | Technologies |
|---|---|
| Frontend | Next.js 14, React 18, TypeScript, TanStack Query, Zustand |
| Backend | Node.js, Express, TypeScript, Zod |
| Database | PostgreSQL, Neon, Drizzle ORM and Drizzle Kit |
| Worker agent | Node.js, TypeScript, WebSocket (`ws`) |
| ML and runtimes | Ollama; Python, FastAPI, PyTorch, Transformers; Docker for the standalone sample |
| Communication | HTTP/HTTPS, WebSocket |
| Testing | Vitest, Supertest, Node.js test runner (`node:test`) |

## Repository

```text
apps/
  control-plane/    Express API, modules, Drizzle schema and migrations
  web/              Next.js dashboard and public pages
workers/
  agent/            Enrollment, hardware discovery, connection and runtimes
docker/
  ml-sentiment/     Standalone FastAPI sentiment sample
docs/               Architecture, component references and development guides
```

## Getting Started

The applications are independent npm packages, not a root workspace. Install each package, configure local environment values as described in the [configuration guide](docs/infrastructure/configuration.md), and apply database migrations:

```bash
npm ci --prefix apps/control-plane
npm ci --prefix apps/web
npm ci --prefix workers/agent
npm run db:migrate --prefix apps/control-plane
```

The [local stack guide](docs/guides/run-local-stack.md) covers database configuration and migrations, control-plane and frontend startup, and worker enrollment. See [worker lifecycle](docs/worker/lifecycle.md) for reconnect and shutdown details, and the [sentiment inference demo](docs/guides/sentiment-demo.md) for an end-to-end runtime example. Package scripts and environment names are listed in [local development](docs/infrastructure/local-development.md) and [configuration](docs/infrastructure/configuration.md).

## Documentation

| Topic | Reference | Topic | Reference |
|---|---|---|---|
| Architecture | [System design](docs/architecture/README.md) | Backend | [Control plane](docs/backend/README.md) |
| Frontend | [Web app](docs/frontend/README.md) | Worker | [Agent](docs/worker/README.md) |
| ML | [Sentiment sample](docs/ml/README.md) | Database | [Schema and migrations](docs/database/README.md) |
| API | [HTTP and worker protocol](docs/api/README.md) | Infrastructure | [Configuration and topology](docs/infrastructure/README.md) |
| Security | [Trust boundaries](docs/security/README.md) | Testing | [Test inventory](docs/testing/README.md) |
| Benchmarks | [Measurement status](docs/benchmarks/README.md) | Guides | [Local development and demos](docs/guides/README.md) |

## Project Status

Horizon is an experimental distributed-inference MVP for trusted, explicitly managed hardware. Worker enrollment, account and model APIs, direct-worker deployments, marketplace requests, API-key inference, and local Ollama inference are present. Hardware discovery, deployment lifecycle, Docker FastAPI integration, and inference usage reporting are partial; the scheduler is not integrated into deployment creation.

Automatic failover, durable distributed queuing, model parallelism, verified compute accounting/credits, production-readiness claims, and performance benchmarks are not implemented. See the [implementation status](docs/overview/implementation-status.md) for evidence and limitations.

## Contributors

Built by **Team Multi Horizon**. Verified repository contributors: [Hellkryptonium](https://github.com/Hellkryptonium) and [Kapil Prajapati](https://github.com/Kapil-Prajapati123).

<div align="center">
  <a href="https://github.com/Hellkryptonium/horizon-ai-runtime">GitHub</a> ·
  <a href="https://horizonruntimeai.tech/">Website</a> ·
  <a href="docs/README.md">Engineering documentation</a>
</div>
