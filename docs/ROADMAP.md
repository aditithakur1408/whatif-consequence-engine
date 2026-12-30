# Roadmap — WhatIf

## Release 0 — Project foundation
**Goal:** agree on the problem, release boundary, architecture, and acceptance criteria.
- [x] Draft ten planning documents.
- [ ] Confirm target audience and primary decision domain.
- [ ] Validate the problem with 3–5 potential users.
- [ ] Review the MVP journey and quality targets.
- [ ] Record accepted technology decisions.

## Release 1 — Deterministic full-stack MVP
**Goal:** a user can create a decision model, run it, compare changed inputs, and reopen the results.

### Must have
- User identity and private project ownership.
- Create, list, edit, and reopen decision projects.
- Define at least two options / scenarios.
- Define typed variables, units, bounds, and supported formulas.
- Validate dependencies and reject invalid / cyclic models.
- Run deterministic calculations on the server.
- Save immutable model versions and reproducible simulation runs.
- Compare two or more runs and show inputs alongside outputs.
- Clear loading, empty, success, and error states.

### Should have
- Baseline, optimistic, and pessimistic input presets.
- Export a run summary as JSON or CSV.
- Responsive layout and keyboard-accessible alternative to graph editing.

### Could have
- AI-assisted draft model generation with user review.
- Sensitivity analysis for identifying influential variables.

### Won't have in Release 1
- Monte Carlo simulation.
- Real-time collaboration and WebSockets.
- External live data integrations.
- Autonomous recommendations or decision execution.
- Public sharing, social feed, or marketplace.
- Professional advice in regulated domains.

## Release 2 — Uncertainty and sensitivity
- Monte Carlo simulation with configurable distributions and reproducible random seeds.
- Sensitivity analysis and clearer uncertainty visualisations.
- Background jobs if measured run times require them.
- Exportable reports.

## Release 3 — Collaboration and AI assistance
- Shared projects, roles, and audit history.
- AI-generated draft models from natural language, with validation and explicit user approval.
- Collaboration only after access-control and conflict behaviour are specified.

## MVP completion test
A user can create a project, define two alternatives and a valid model, run it, change an input, compare the results, refresh the browser, and reopen both runs. Every displayed output can be traced to its saved model version and input snapshot.
