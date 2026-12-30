# Working Rules for AI and Contributors

## Read before editing
1. Read `README.md` and `AI_CONTEXT.md`.
2. Read the relevant documents in `docs/`.
3. Inspect existing files before proposing structural changes.

## Scope and decision rules
- The project is currently planning-only. Do not claim that features exist.
- Treat items marked **Proposed**, **Assumption**, or **Open** as unconfirmed.
- Do not expand the MVP without recording the scope impact in `docs/ROADMAP.md`.
- Do not add dependencies, external services, or infrastructure without explaining the need, simpler alternative, cost, and failure modes.
- Keep deterministic simulation logic independent from LLM calls.
- Never let an LLM directly write authoritative result values to the database without schema validation and explicit user confirmation.

## Engineering expectations
- Use TypeScript for frontend and backend code when implementation begins.
- Validate all API inputs on the server.
- Enforce ownership and authorization on the server; hiding a button is not authorization.
- Store scenario versions and simulation inputs so a result can be reproduced.
- Use transactions for multi-record changes that must succeed or fail together.
- Handle loading, empty, success, validation-error, permission-error, and network-error states.
- Do not log passwords, tokens, private user content, or API keys.

## Safety and correctness
- Label all simulations as estimates based on user-supplied assumptions.
- Show units and distinguish inputs from calculated outputs.
- Avoid presenting outputs in regulated high-stakes domains as professional advice.
- Never invent data sources or claim a simulation was validated when it was not.

## Verification and reporting
- Do not invent build or test commands. Check `package.json` and project configuration first.
- For every change, report files changed, checks actually run, results, and anything untested.
- Preserve unrelated work. Never commit secrets, force-push, or delete user work without permission.
- Update `docs/PROGRESS.md` when verified project status changes.
