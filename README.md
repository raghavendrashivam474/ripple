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
| **Primary Language** | R (`>= 4.4.0`, verified on `4.6.2`) |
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
* **Current Sprint:** `R00.3` — Project Architecture & Directory Scaffolding
* **Status:** **Architecture Implemented / In Progress**

RIPPLE has established its reproducible runtime (`renv`), dependency lockfile, and architectural directory layout separating application UI (`app/`), computational engines (`R/`), test organization (`tests/`), experiments (`experiments/`), and assets (`www/`). Simulation algorithms and reactive Shiny components will be introduced in subsequent milestones.

---

## 5. Repository Structure

The repository follows an R-native layered architecture designed for modularity, strict Shiny isolation, and testability:

```text
ripple/
├── app/                  # Shiny presentation layer (UI, server, modules)
│   └── modules/          # User-facing modules (network, sim, comparison, learning)
├── R/                    # Reusable, Shiny-independent computational logic
│   ├── domain/           # Core domain entities (Experiment, Population, Results)
│   ├── network/          # Network generation (Watts-Strogatz)
│   ├── simulation/       # Independent simulation engines (Agent SI, Math SI)
│   ├── analysis/         # Metrics, trajectory alignment, comparative analysis
│   ├── services/         # Cross-layer services (orchestration, export)
│   └── validation/       # Centralized parameter and configuration validators
├── tests/
│   └── testthat/         # Automated unit, regression, and property tests (R00.4+)
├── experiments/          # Reproducible experiment configurations and outputs
├── www/                  # Static assets (CSS stylesheet)
├── docs/                 # Architectural, model, and sprint documentation
│   ├── PROJECT_VISION.md
│   ├── ARCHITECTURE.md
│   ├── MODEL_ASSUMPTIONS.md
│   ├── DEVELOPMENT.md
│   └── sprints/          # Sprint plans and post-completion reports
├── DESCRIPTION           # R package metadata
├── renv.lock             # Deterministic dependency lockfile
├── .Rprofile             # Project startup and renv activation hook
├── .gitignore            # R/Shiny/renv exclusion rules
└── LICENSE               # MIT Open-Source License
```

## 6. Development, Workflow & Governance

RIPPLE follows strict engineering standards designed for scientific clarity and reproducibility:

   - Branching Strategy: Feature branches (`feat/`, `fix/`, `docs/`, `chore/`) merged into protected
     `main` via Pull Requests. Direct pushes to main are restricted.
   - Commit Conventions: Structured Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
   - Dependency Isolation: Strict local package isolation using `renv.` Global library contamination is 
     forbidden.
   - Architectural Change Control: Contributors are not permitted to silently alter project architecture or
     finalized model assumptions. Any proposed change requires an Architecture Decision Record
     (`docs/proposals/ADR-XXXX-*.md`) submitted for Project Lead review.

For complete onboarding instructions, environment setup, and development conventions, see 
`docs/DEVELOPMENT.md`.

## 7. License

> This project is licensed under the MIT License — see the LICENSE file for details.