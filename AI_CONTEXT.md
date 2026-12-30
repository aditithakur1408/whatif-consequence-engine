# WhatIf — AI Context

## Stable goal
Build WhatIf, a full-stack decision-modelling application. Users describe a decision, define alternatives and variables, run transparent simulations, and compare possible outcomes.

## Product principles
- Treat simulation as conditional exploration, not prediction.
- Keep calculations separate from AI-generated text.
- Show assumptions, units, ranges, and uncertainty next to results.
- Never present an AI explanation as a computed fact.
- Let users inspect and edit every generated model before running it.
- Preserve scenario versions so changes can be compared or reversed.

## Current stage
Planning only. The ten project foundation documents are being drafted. No product code or tests exist.

## Working MVP proposal
- Create a decision project.
- Add options / scenarios and numeric or categorical variables.
- Define simple formulas and dependencies.
- Run deterministic calculations.
- Compare baseline, optimistic, and pessimistic assumptions.
- Save and reopen projects.
- Show a clear explanation of inputs and outputs.

Monte Carlo simulation, collaboration, real-time updates, external data integrations, and autonomous AI recommendations are later candidates, not MVP commitments.

## Proposed stack
React + TypeScript + Vite, Tailwind CSS, React Flow, Recharts, Node.js + Express + TypeScript, PostgreSQL + Prisma, and Zod.

## Current task
Review this plan for missing requirements and risks before implementation. Do not silently convert proposals into accepted decisions. If a user-facing choice is unclear, state the assumption and ask for confirmation.

## Read next
- `docs/REQUIREMENTS.md` for behaviour and acceptance criteria.
- `docs/ARCHITECTURE.md` for system boundaries and data model.
- `docs/TECH_STACK.md` for alternatives and evidence still needed.
- `docs/ROADMAP.md` for release boundaries.
- `docs/DECISIONS.md` for proposed / accepted decisions.
- `docs/PROGRESS.md` for the latest verified status.
