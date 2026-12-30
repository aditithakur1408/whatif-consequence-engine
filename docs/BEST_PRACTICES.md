# Best Practices — WhatIf

## Product and simulation correctness
- Clearly label outputs as scenarios / estimates, never guaranteed predictions.
- Display every input, unit, assumption, formula, and model version behind a result.
- Distinguish user-provided values, defaults, and calculated outputs.
- Never silently substitute missing values with invented values.
- Use deterministic calculations for the same version and inputs.
- Make uncertainty visible; do not imply precision unsupported by the inputs.
- Keep AI text separate from the calculation result and label AI-generated explanations.

## Model and formula safety
- Define a small, documented expression language.
- Never use `eval`, `Function`, or execute user-provided JavaScript.
- Whitelist operators and supported functions.
- Detect unknown variables, circular dependencies, invalid units, non-finite values, division by zero, and excessive model size.
- Apply input bounds and execution limits.
- Version model definitions; never mutate a version already used by a saved run.

## Frontend
- Use TypeScript types for API responses and model objects.
- Keep components focused; separate graph editing, forms, simulation results, and project navigation.
- Provide empty, loading, success, validation, permission, and network-failure states.
- Preserve user-entered drafts after recoverable failures.
- Make the graph editor keyboard-accessible where possible; provide a non-graph form / list alternative for essential operations.
- Do not use colour alone to communicate status or risk.

## Backend and API
- Validate all input on the server.
- Authenticate first, then authorize ownership / membership for every private resource.
- Use consistent error response shapes and appropriate HTTP status codes.
- Add idempotency to operations where retries could create duplicate runs or versions.
- Use transactions for writes that must succeed together.
- Keep controllers thin; place domain rules in services and simulation logic in a pure module.
- Set request size and execution limits.

## Database
- Use foreign keys, unique constraints, and indexes based on measured query patterns.
- Store immutable model-version snapshots and reproducible run snapshots.
- Use migrations; do not edit production schema manually.
- Define retention and deletion behaviour before collecting sensitive data.

## AI integration
- Treat model output as untrusted input.
- Require schema validation and user review before a generated model can be saved or run.
- Do not let AI invent numeric facts or external evidence.
- Provide a manual path when AI is unavailable.
- Do not send private project content to a provider without a clear disclosure and user consent.

## Testing
- Unit-test formula evaluation and dependency ordering.
- Test edge cases: zero, negative values where valid, very large values, missing values, circular dependencies, and division by zero.
- Test authorization with two users.
- Test transaction rollback and retry / idempotency behaviour.
- Add end-to-end tests for create → model → run → compare → reopen.
- Record what was actually tested; do not claim coverage without evidence.

## Secrets and operations
- Keep `.env` out of Git and provide `.env.example` with placeholder names only.
- Never log passwords, tokens, API keys, or private decision text.
- Add structured error logs without sensitive payloads.
- Document backup, restore, and data deletion procedures before production use.
