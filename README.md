# WhatIf — The Consequence Engine

> Explore decisions by modelling assumptions, changing variables, and comparing possible outcomes. WhatIf is a decision-support tool, not a future-prediction service.

## Project status
- **Stage:** Planning and project foundation. No application features have been implemented yet.
- **Initial product direction:** A full-stack web app with a conversational setup flow and a visual scenario workspace.
- **Audience:** Not finalised. The first MVP will use a student / small-team planning scenario as its example domain; this is a working assumption, not a confirmed product boundary.
- **Core principle:** Deterministic calculations and explicit assumptions produce the numbers. AI may help structure inputs and explain results, but must not invent or silently alter calculated outcomes.

## The problem
People making consequential decisions often compare options informally, keep assumptions in scattered notes, and struggle to understand which variables drive an outcome. WhatIf aims to make those assumptions visible and let users compare alternative scenarios in one place.

## MVP journey
1. A user creates a decision project and describes the situation.
2. The user defines options, variables, constraints, and a time horizon.
3. WhatIf creates an editable scenario model.
4. The user runs a baseline calculation and optional optimistic / base / pessimistic cases.
5. The user changes an input and reruns the model.
6. The user compares outcomes, sees the assumptions, and saves a version.

## Proposed stack
- Frontend: React + TypeScript + Vite
- UI styling: Tailwind CSS
- Visual model editor: React Flow
- Charts: Recharts
- Backend: Node.js + Express + TypeScript
- Database: PostgreSQL + Prisma
- Validation: Zod
- Authentication: defer provider choice; implement secure server-side authorization before private user data is exposed.

See [requirements](docs/REQUIREMENTS.md), [architecture](docs/ARCHITECTURE.md), [technology decisions](docs/TECH_STACK.md), and [roadmap](docs/ROADMAP.md).

## Local setup
This repository currently contains planning documents only. There is no `package.json`, application server, database migration, or test command yet. Do not run application setup commands until the implementation plan is approved.

## Important limitations
- Simulation outputs are conditional estimates, not predictions or guarantees.
- Every result must show the inputs and assumptions that produced it.
- AI-generated models must be reviewed by the user before execution.
- Financial, medical, legal, and other high-stakes recommendations are outside the MVP.
