# Shiny Modules (`app/modules/`)

> **Status:** R00.3 scaffolding only — no implementation.

## Intended Modules (R00.5+)

| Module | User-Facing Responsibility |
| --- | --- |
| `network_module.R` | Network construction and inspection UI |
| `simulation_module.R` | Simulation execution and stepping UI |
| `comparison_module.R` | Comparative results UI (ABM vs mathematical) |
| `learning_module.R` | Pedagogical interpretation UI |

## Rules

- No computational algorithms inside UI modules — they call `R/` layers.
- Modules never reach into each other; they communicate through explicit, documented application-level interfaces.