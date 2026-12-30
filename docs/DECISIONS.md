# Decision Log — WhatIf

Decision status:
- **Proposed:** recommended but not yet confirmed by the project owner.
- **Accepted:** explicitly agreed and ready to guide implementation.
- **Superseded:** replaced by a later decision; retain the record.

## D01 — Full-stack web application
- **Date:** 30 December 2026
- **Status:** Proposed
- **Context:** The project direction selected is WhatIf, and the preferred build type is full-stack.
- **Options:** Native mobile app; web app; desktop application.
- **Choice:** Start with a responsive web application.
- **Reason:** One browser-based product can demonstrate frontend, backend, API, database, and simulation engineering.
- **Cost / drawback:** Browser capabilities and offline behaviour may be limited.
- **Review trigger:** Validated user research shows a native capability is essential.

## D02 — Conversational setup plus visual workspace
- **Date:** 30 December 2026
- **Status:** Proposed
- **Context:** A conversational description can make model creation approachable, while a visual workspace makes assumptions and dependencies inspectable.
- **Options:** Visual-only; chat-only; both.
- **Choice:** Plan for both, but make manual visual / form-based model creation the reliable MVP path.
- **Reason:** AI should accelerate setup without becoming required for correctness.
- **Cost / drawback:** Two interaction modes increase UX and testing scope.
- **Review trigger:** Usability tests show one mode is confusing or unnecessary.

## D03 — Deterministic engine before Monte Carlo
- **Date:** 30 December 2026
- **Status:** Proposed
- **Context:** Randomised simulations are difficult to trust if basic formulas, units, and versioning are not reliable.
- **Options:** Start with Monte Carlo; start with deterministic calculations; rely on AI-generated outcomes.
- **Choice:** Implement and test deterministic calculations first.
- **Reason:** Reproducible outputs and explicit assumptions are foundational.
- **Cost / drawback:** Early scenarios are less expressive about uncertainty.
- **Review trigger:** Deterministic model semantics and validation are stable.

## D04 — PostgreSQL as initial database
- **Date:** 30 December 2026
- **Status:** Proposed
- **Context:** Users, projects, model versions, and runs have explicit relationships and integrity requirements.
- **Options:** PostgreSQL; MongoDB.
- **Choice:** PostgreSQL with Prisma as the initial proposal.
- **Reason:** Foreign keys, unique constraints, and transactions fit ownership and reproducibility requirements.
- **Cost / drawback:** Schema changes require migrations and planning.
- **Review trigger:** A prototype reveals document-oriented access is materially better.

## D05 — Defer Redis, WebSockets, microservices, and vector database
- **Date:** 30 December 2026
- **Status:** Proposed
- **Context:** These tools add operational complexity and are not required by the initial journey.
- **Choice:** Begin with a modular monolith and ordinary REST requests.
- **Reason:** Add infrastructure only when a measured requirement justifies it.
- **Cost / drawback:** Long-running jobs and live collaboration will need later design.
- **Review trigger:** Measured execution time, traffic, or collaboration needs exceed the simple design.
