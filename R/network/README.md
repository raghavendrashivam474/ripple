# Network Layer (`R/network/`)

> **R00.3 scaffolding only — no implementation.**

Responsibility: network construction and network operations.
v0.1.0 target: Watts-Strogatz small-world `WS(N, K, p)`.

- Independent of UI state and simulation presentation.
- Bounds (`N >= 3`, `K` even with `K < N`, `p` in `[0, 1]`) are defined in
  `docs/MODEL_ASSUMPTIONS.md`; validators are not implemented in R00.3.

Intended future file (not created in R00.3): `smallworld.R` (RIPPLE-01).