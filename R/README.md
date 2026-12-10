# RIPPLE Computational Layers (`R/`)

> **R00.3 scaffolding only — no implementation.**

`R/` contains reusable computational and domain logic. It must remain
independent of Shiny.

## Layers

- `domain/` — Experiment, Population, Results concepts.
- `network/` — Network construction (Watts-Strogatz in v0.1.0).
- `simulation/` — Independent agent-based and aggregate mathematical SI engines.
- `analysis/` — Metrics and comparison of simulation outputs.
- `services/` — Experiment orchestration and export coordination.
- `validation/` — Central input and configuration validation.

## Rules

- No Shiny dependency, reactive values, or UI code in `R/`.
- Simulation engines stay independently testable.
- `docs/ARCHITECTURE.md` and `docs/MODEL_ASSUMPTIONS.md` are authoritative.

Implementation is reserved for RIPPLE-01 and later.