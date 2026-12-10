# RIPPLE: An Interactive Information Diffusion Laboratory

> **"Don't just watch information spread. Understand why it spreads."**

RIPPLE is an educational computational modelling platform engineered in R and Shiny to explore how ideas, information, and behaviors diffuse through interconnected populations.

---

## 1. Project Philosophy & Identity

Most network diffusion demonstrations present visualizations of contagion as black-box animations. RIPPLE approaches diffusion through three core educational activities:

* **Simulation:** *What happens?* Observe diffusion mechanics through discrete network interactions and aggregate population dynamics.
* **Experiment:** *What happens when we change something?* Systematically vary network topology (e.g., rewiring probability in small-world networks), transmission probabilities, and initial seeding strategies.
* **Learning:** *Why did the result change?* Compare micro-level agent behaviors with macro-level mathematical curves to identify the drivers of emergent propagation patterns.

---

## 2. Core Architectural Approach: Hybrid Simulation

RIPPLE utilizes a **hybrid simulation architecture** designed to preserve two distinct, independently understandable paradigms:

1. **Agent-Based Network Simulation (ABM):**
   * Operates over explicit graph structures (Watts–Strogatz small-world networks in v0.1).
   * Models stochastic state transitions between discrete individuals (Susceptible $\rightarrow$ Informed).
   * Captures path dependency, local clustering effects, and network bottlenecks.

2. **Aggregate Mathematical Simulation:**
   * Operates over differential/difference equation formulations of SI diffusion across homogeneous population compartments.
   * Provides rapid deterministic baselines for macro-level propagation speed and saturation.

> **Design Boundary:** The ABM and Aggregate models share experiment parameter definitions and comparable output interfaces, but **they are not forced into a tangled single implementation**, nor does RIPPLE claim that the two models are mathematically equivalent. Discrepancies between network topology dynamics and mean-field assumptions are treated as core educational learning moments.

---

## 3. Scope for Release Target v0.1.0

The initial release (*The First Propagation Laboratory*) focuses on building a verified, reproducible baseline:

| Dimension | v0.1.0 Target |
| :--- | :--- |
| **Primary Language** | R |
| **User Interface** | Shiny |
| **Network Topology** | Watts–Strogatz Small-World Network |
| **Agent-Based Model** | Susceptible–Informed (SI) Diffusion |
| **Aggregate Model** | Compartmental Mathematical SI |
| **Dependency Management** | `renv` |
| **Testing Framework** | `testthat` |
| **Target Audience** | Students, educators, and researchers studying complex systems |

---

## 4. Current Development Status

* **Current Milestone:** `RIPPLE-00` — Engineering Foundation
* **Current Task:** `R00.1` — Repository Bootstrap
* **Status:** **Early Foundation / In Progress**

RIPPLE is in its foundational setup phase. No simulation engines, network generators, or Shiny presentation layers have been implemented yet. Current development focuses strictly on repository governance, documentation baselines, and architectural change controls.

---

## 5. Repository Structure

The current repository layout reflects the foundational bootstrap state:

```text
ripple/
├── .gitignore          # R, Shiny, renv, and OS-specific exclusion rules
├── LICENSE             # MIT Open-Source License
├── README.md           # Project identity, architecture summary, and status
└── docs/               # Foundational engineering and design documentation
    ├── PROJECT_VISION.md      # Purpose, philosophy, audience, and scope boundaries
    ├── ARCHITECTURE.md        # Modular layered architecture and hybrid model design
    ├── MODEL_ASSUMPTIONS.md   # SI diffusion mechanics and small-world hypotheses
    └── DEVELOPMENT.md         # Git workflow, branch/commit standards, and ADR protocol

```

> **Note:** Application source modules (`R/`), Shiny UI/server files (`app.R`), and automated test suites (`tests/`) will be introduced in subsequent RIPPLE-00 milestone tasks.

## 6. Development, Workflow & Governance

RIPPLE follows strict engineering standards designed for scientific clarity and reproducibility:

* **Branching Strategy:** Lightweight feature branches (`feat/`, `fix/`, `docs/`, `refactor/`, `test/`) merged into a protected `main` branch via Pull Requests. Direct pushes to `main` are restricted.
* **Commit Conventions:** Structured Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, etc.).
* **Architectural Change Control:** Contributors are not permitted to silently alter project architecture or finalized model assumptions. Any proposed change requires an Architecture Decision Record (`docs/proposals/ADR-XXXX-*.md`) submitted for Project Owner review.

For full development setup, workflow standards, and testing procedures, consult [`docs/DEVELOPMENT.md`](https://www.google.com/search?q=docs/DEVELOPMENT.md).

## 7. License

This project is licensed under the MIT License — see the [`LICENSE`](https://www.google.com/search?q=LICENSE) file for details.

```