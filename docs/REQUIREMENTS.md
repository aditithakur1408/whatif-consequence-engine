# Requirements — WhatIf

Status key: **Proposed** = working product decision awaiting confirmation; **MVP** = intended first-release scope; **Later** = excluded from first release.

## Users and roles
- **Registered user (MVP):** creates and manages their own decision projects.
- **Collaborator (Later):** can view or edit a shared project after permissions are designed.
- **Administrator (Later):** handles abuse reports and account support if the service needs this role.

## Functional requirements

### F01 — Create a decision project (MVP)
A signed-in user can create a project with a title, problem description, and optional time horizon.
- **Success:** one project is saved and appears in the user's project list.
- **Failure:** missing title is identified; no incomplete project is created.
- **Authorization:** the project owner is taken from the authenticated session, not a client-supplied owner ID.

### F02 — Define options and scenarios (MVP)
A user can add at least two alternatives and label each one.
- **Success:** alternatives appear in the project and can be edited.
- **Failure:** duplicate or blank labels are rejected with a useful message.

### F03 — Define model variables (MVP)
A user can add named inputs with a type, value, unit where relevant, and optional lower / upper bounds.
- **Success:** valid variables are saved and displayed with their units.
- **Failure:** invalid types, non-finite numbers, or values outside configured bounds are rejected.

### F04 — Define calculation rules (MVP)
A user can define supported formulas and dependencies between variables.
- **Success:** the server validates the model and returns calculated outputs.
- **Failure:** unknown variables, circular dependencies, invalid operators, or division by zero produce actionable validation errors; no partial result is saved.

### F05 — Run and compare scenarios (MVP)
A user can run a baseline and compare alternative input sets.
- **Success:** each result is linked to the exact model version and input set used.
- **Failure:** an invalid model cannot run and the user sees which rule needs correction.

### F06 — Explain assumptions (MVP)
A result view displays inputs, units, formulas / calculation method, and assumptions.
- **Success:** a user can trace an output back to its inputs.
- **Failure:** missing metadata is marked unknown rather than silently guessed.

### F07 — Save and reopen a project (MVP)
A user can leave and later reopen a project with its model and prior runs.
- **Success:** saved versions and results remain associated with the project.
- **Failure:** an unavailable project returns a safe not-found response without exposing another user's data.

### F08 — Generate a draft model from natural language (Later / optional)
AI may suggest a structured draft from a user's description.
- **Success:** the draft is shown for review and editing before it is saved or run.
- **Failure:** malformed or unsupported output is rejected; the user can continue manually.
- **Constraint:** AI must not fabricate numeric inputs or claim external facts without a cited, verified source.

## Non-functional requirements (proposed targets; not yet measured)

| Quality | Proposed target | How to verify |
|---|---|---|
| Correctness | Same model version and inputs produce the same deterministic result | Repeat the same run and compare outputs |
| Privacy | A user cannot read or modify another user's private projects | Automated authorization tests using two accounts |
| Reliability | A failed model save leaves no partial model version | Force a database failure and inspect persisted records |
| Performance | 95% of ordinary project reads complete within 2 seconds under a documented test load | Load test with a stated dataset and concurrency |
| Usability | Core create-edit-run-compare journey works on a mobile-width browser | Task-based usability test |
| Accessibility | Main flows support keyboard navigation and meaningful labels | Keyboard and automated accessibility checks |

These are proposed quality targets, not measured results.

## Acceptance journey
1. User signs in and creates a project.
2. User adds two options and defines variables with units.
3. User defines a valid formula and saves the model.
4. User runs the model and sees a result with traceable inputs.
5. User changes an input, runs again, and compares the two results.
6. User refreshes the browser and can reopen the project and both runs.

## Recovery and failure paths
- **Signed out:** redirect to sign-in or return an authentication error; preserve unsaved work locally where safe.
- **Invalid model:** identify the specific variable or formula; do not store a partial run.
- **Duplicate submission / lost response:** use a request ID or safe retry strategy so retrying a run does not create ambiguous duplicate records.
- **Database unavailable:** show a retryable error and do not display false success.
- **Unauthorized project ID:** return a safe not-found / forbidden response without leaking project details.
- **AI unavailable:** allow manual model creation; AI is not required for core simulation.

## Explicitly out of scope for MVP
- Professional financial, medical, legal, or other regulated advice.
- Claims that the system predicts the future.
- Live collaborative editing and real-time notifications.
- External data feeds and automatic web research.
- Marketplace, social feed, or public sharing.
- Autonomous execution of decisions.
