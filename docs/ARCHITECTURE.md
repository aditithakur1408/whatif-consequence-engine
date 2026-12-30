# Architecture — WhatIf

## Proposed high-level architecture

```text
Browser (React + TypeScript)
  ├─ Project workspace and forms
  ├─ Visual scenario graph (React Flow)
  └─ Result charts and comparison views
          │ HTTPS / JSON REST
          ▼
Node.js + Express API
  ├─ Authentication and authorization
  ├─ Request validation (Zod)
  ├─ Project and model services
  ├─ Simulation engine (pure TypeScript module)
  └─ Optional AI adapter (later; isolated boundary)
          │ Prisma
          ▼
PostgreSQL
  ├─ Users
  ├─ Projects
  ├─ Model versions
  ├─ Variables and scenario definitions
  └─ Simulation runs and outputs
```

The browser handles interaction and presentation. The API is the authority for validation, ownership, and persistence. The simulation engine performs deterministic calculations and should be testable without an HTTP server or AI provider.

## One request: run a simulation
1. Browser sends a project / model version reference and scenario input overrides to `POST /api/projects/:projectId/runs`, with an idempotency key.
2. Express authenticates the session and checks that the user owns or may access the project.
3. Zod validates the request shape, supported variable types, numeric ranges, and payload size.
4. The model service loads the selected immutable model version from PostgreSQL.
5. The simulation engine validates dependencies, evaluates formulas in a safe supported expression format, and calculates outputs.
6. The API stores the run, input snapshot, output snapshot, and model version reference in one transaction.
7. API returns the run ID, outputs, units, and calculation metadata.
8. Browser displays results and the assumptions used.

## Failure and recovery
- Authentication failure: `401`; ask the user to sign in.
- Permission failure: `403` or safe `404`; do not disclose whether another user's project exists.
- Invalid model or input: `400` / `422` with field-level error details.
- Duplicate request key: return the existing run or a conflict according to the final idempotency design.
- Database failure: transaction rolls back; return a retryable server error.
- Lost response after a successful save: retry with the same idempotency key and return the original run.
- AI provider failure: core manual modelling and deterministic simulation remain available.

## Proposed data model

### User
- `id` (primary key)
- `email` (unique)
- `passwordHash` or external identity reference (never store plaintext passwords)
- `createdAt`, `updatedAt`

### Project
- `id` (primary key)
- `ownerId` (foreign key to User)
- `title`, `description`
- `createdAt`, `updatedAt`

### ModelVersion
- `id` (primary key)
- `projectId` (foreign key to Project)
- `versionNumber`
- `modelDefinition` (validated JSON structure)
- `createdAt`
- Unique constraint: `(projectId, versionNumber)`

### SimulationRun
- `id` (primary key)
- `projectId`, `modelVersionId` (foreign keys)
- `requestKey` (idempotency key, unique in the appropriate owner / project scope)
- `inputSnapshot`, `outputSnapshot` (JSON)
- `status`, `createdAt`
- Store enough metadata to reproduce the run.

### Future entities
- `ProjectMembership` for collaboration.
- `AIGeneration` for audited AI draft requests, provider metadata, and user approval state.

## Relationships and consistency
- One user owns many projects.
- One project has many immutable model versions.
- One model version has many simulation runs.
- A run must reference the exact model version used.
- Saving a model version and its related records must be transactional.
- Deleting a project should follow a documented retention policy; do not cascade-delete user data without an explicit product decision.

## Security and privacy
- Derive user identity from the authenticated server session.
- Check ownership on every private project and run endpoint.
- Validate model JSON and formula operations server-side.
- Do not use `eval` or execute arbitrary JavaScript supplied by users.
- Keep secrets in environment variables and out of Git.
- Limit request size and formula complexity to reduce abuse.
- Avoid collecting sensitive personal information in decision descriptions.

## API sketch (proposed)
- `POST /api/projects` — create project
- `GET /api/projects` — list current user's projects
- `GET /api/projects/:id` — read project
- `PATCH /api/projects/:id` — update project metadata
- `POST /api/projects/:id/model-versions` — save model version
- `GET /api/projects/:id/model-versions` — list versions
- `POST /api/projects/:id/runs` — execute a simulation
- `GET /api/projects/:id/runs` — list runs
- `GET /api/runs/:runId` — read a run after authorization

These routes are a design proposal, not implemented endpoints.
