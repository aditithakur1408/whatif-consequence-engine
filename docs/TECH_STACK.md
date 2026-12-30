# Technology Stack — WhatIf

## Workload that drives the choices
WhatIf is an interactive, private dashboard with editable graphs, forms, charts, API-backed projects, and a calculation engine. The first release does not require independent microservices or real-time collaboration.

## Proposed choices

| Layer | Proposed choice | Reason | Trade-off / question |
|---|---|---|---|
| Frontend | React + TypeScript + Vite | Interactive dashboard and typed UI | SEO is not a core MVP requirement |
| Styling | Tailwind CSS | Fast consistent UI iteration | Establish component and accessibility conventions |
| Graph editor | React Flow | Node-and-edge editing | Validate complexity and custom-node needs with a prototype |
| Charts | Recharts | Scenario comparison charts | Check whether charts communicate uncertainty clearly |
| Backend | Node.js + Express + TypeScript | Familiar JavaScript ecosystem and REST API | Add explicit structure, validation, and error handling |
| Database | PostgreSQL | Relational ownership, versions, and runs | JSON model snapshots need schema validation |
| ORM | Prisma | Typed data access and migrations | Confirm transaction and JSON-field behaviour for required writes |
| Validation | Zod | Shared, explicit request and model validation | Avoid relying on client-only validation |
| Testing | Vitest / Supertest (proposed) | Unit and API tests | Confirm tooling when implementation starts |

## Alternatives to investigate
- **Frontend:** React + Vite versus Next.js. Next.js becomes more attractive if public, indexable content becomes a major product requirement.
- **Backend:** Express versus NestJS. NestJS provides stronger conventions but adds framework structure.
- **Database:** PostgreSQL versus MongoDB. PostgreSQL is the starting preference because users, projects, versions, and runs have clear relationships and integrity rules.
- **Graph UI:** React Flow versus a custom SVG / Canvas editor. React Flow reduces initial interaction work; a custom editor may be justified by specialised layout or scale requirements.
- **Simulation:** synchronous API execution versus background jobs. Start synchronous for bounded small models; measure before adding a queue.

## Additional tools: defer until evidence exists
- Redis / BullMQ: add only when simulation duration or queueing needs are measured.
- WebSockets: add only when users need immediate shared updates.
- Vector database: not needed for the deterministic MVP.
- Kafka / microservices: not justified for a first single-application release.
- Monte Carlo: a later simulation capability after deterministic model semantics and validation are reliable.
- LLM provider: optional natural-language draft generation; keep it behind an adapter and never make it a dependency of core calculations.

## Experiments before implementation decisions are final
1. Build a small React Flow proof of concept with typed custom nodes and edge validation.
2. Test a safe formula evaluator with dependency ordering, circular dependency detection, and division-by-zero handling.
3. Compare Prisma transaction patterns for saving model versions and simulation runs.
4. Measure a representative simulation model to decide whether synchronous execution is sufficient.

## Decision matrix (initial qualitative estimate)
Scores are provisional 1–5 ratings, not measured evidence.

| Criterion | Weight | React + Vite | Next.js |
|---|---:|---:|---:|
| Interactive dashboard fit | 40% | 5 | 5 |
| Simplicity for private MVP | 30% | 5 | 3 |
| Team familiarity / learning path | 20% | 4 | 3 |
| Public SEO needs | 10% | 2 | 5 |
| Weighted score | 100% | 4.4 | 4.0 |

Revisit the scores if public pages or server rendering become important. Record trial evidence before treating this matrix as final.
