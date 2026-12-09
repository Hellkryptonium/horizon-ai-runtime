# Architecture

Scope: implemented process boundaries, protocols, data flow, and lifecycle models. Planned systems are marked explicitly.

| Document | Contents |
|---|---|
| [System design](system-design.md) | Applications, runtimes, dependencies, and topology assumptions |
| [Data flow](data-flow.md) | Protocols, persistence, process-local state, and external services |
| [Sequence diagrams](sequence-diagrams.md) | Enrollment, authentication, deployment, inference, marketplace |
| [State machines](state-machines.md) | Worker, deployment, marketplace, and inference states |
| [Trust boundaries](../security/trust-boundaries.md) | Public-safe principal and process boundaries |

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f` (2026-12-09). See [backend](../backend/README.md), [worker](../worker/README.md), and [database](../database/README.md).