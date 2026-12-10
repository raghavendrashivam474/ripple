# Simulation Layer (`R/simulation/`)

> **R00.3 scaffolding only — no implementation.**

Responsibility: two independent SI simulation engines.

- Agent-based SI over explicit graphs (future `agent_si.R`, RIPPLE-02).
- Aggregate mathematical SI under homogeneous mixing
  (future `mathematical_si.R`, RIPPLE-03).

Rules:

- Never merge the engines; never assume identical trajectories.
- No Shiny dependency; each engine stays independently testable.
- Transmission mechanics, synchronous updates, and the
  `1 - (1 - beta)^k` multi-neighbor rule are defined in
  `docs/MODEL_ASSUMPTIONS.md`.

No algorithm implementation is permitted in R00.3.