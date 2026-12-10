# RIPPLE Application Layer (`app/`)

> **R00.3 scaffolding only — no implementation.**

## Responsibility

Shiny application composition and user-facing interaction — startup, UI composition, server coordination, and Shiny module integration.

## Rules

- **Shiny is allowed only in this layer.** Computational and modelling logic never belongs here; it lives in `R/` and is called from the app.
- UI modules communicate through explicit application-level interfaces.

## Intended Structure (Implemented in R00.5)

```text
app/
├── app.R        # application entry point / startup
├── ui.R         # UI composition
├── server.R     # server coordination
└── modules/
    ├── network_module.R
    ├── simulation_module.R
    ├── comparison_module.R
    └── learning_module.R

```

The four modules map to the RIPPLE pillars: `network` and `simulation` serve Simulation/Experiment; `comparison` and `learning` serve Learning.

---

*Note: No UI, startup, or reactive code exists yet — that is R00.5 scope.*

```