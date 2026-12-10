# RIPPLE — High-Level Architecture

> **Release Target:** v0.1.0 — The First Propagation Laboratory  
> **Status:** Implemented Structure (R00.3 — Project Architecture & Directory Scaffolding)  
> **Baseline:** `db17380` (R00.2) → `feat/r00.3-project-architecture`

---

## 1. Architectural Philosophy: The Hybrid Model

The defining architectural principle of RIPPLE is the **hybrid simulation paradigm**:

```text
               ┌─────────────────────────────────────────┐
               │          Experiment Definition          │
               │   (Population N, Seed Count, Beta, T)   │
               └────────────────────┬────────────────────┘
                                    │
           ┌────────────────────────┴────────────────────────┐
           ▼                                                 ▼
┌──────────────────────────────┐          ┌──────────────────────────────┐
│  Agent-Based Network Model   │          │  Aggregate Mathematical SI   │
│     (Watts–Strogatz Graph)   │          │   (Differential Equations)   │
│   Discrete, Stochastic, Path- │          │    Deterministic, Continuous │
│          Dependent           │          │          Mean-Field          │
└──────────────┬───────────────┘          └──────────────┬───────────────┘
               │                                                 │
               └────────────────────────┬────────────────────────┘
                                        ▼
                       ┌─────────────────────────────────┐
                       │   Analysis & Comparison Engine   │
                       │    (Aligned Time-Series Curves) │
                       └────────────────┬────────────────┘
                                        ▼
                       ┌─────────────────────────────────┐
                       │     Shiny Presentation Layer    │
                       └─────────────────────────────────┘

```

### Why Both Models Exist Independently

* **Agent-Based Network Simulation:** Operates over explicit adjacency graphs. Models discrete state changes node by node, capturing how local clustering and topological bottlenecks slow or accelerate information flow.
* **Aggregate Mathematical Simulation:** Solves the classical mean-field differential/difference SI equations assuming homogeneous mixing across population compartments.
* **No False Equivalence:** RIPPLE will never force these models into a single blurred implementation, nor claim they produce identical outputs. Comparing the network's stochastic trajectory against the smooth mathematical curve is precisely where the educational value lies.

## 2. Implemented Project Structure (R00.3)

R00.3 implements the approved architecture as a documented, Git-tracked directory structure. No simulation, network-generation, validation, or UI logic exists yet — each layer directory contains a `README.md` recording its responsibility, boundaries, and intended future files.

```text
ripple/
├── app/
│   ├── README.md            # application-layer responsibility (scaffolding only)
│   └── modules/
│       └── README.md        # intended Shiny modules (R00.5+)
├── R/
│   ├── README.md            # computational-layer overview and rules
│   ├── domain/README.md     # Experiment / Population / Results concepts
│   ├── network/README.md    # network construction (Watts-Strogatz, RIPPLE-01)
│   ├── simulation/README.md # agent-based + mathematical engines (RIPPLE-02/03)
│   ├── analysis/README.md   # metrics and comparison (RIPPLE-04)
│   ├── services/README.md   # orchestration and export (RIPPLE-04/05)
│   └── validation/README.md # central validation (validators, future)
├── tests/
│   └── testthat/
│       └── README.md        # test organization conventions (harness is R00.4)
├── experiments/
│   └── README.md            # reproducible experiment artifacts (RIPPLE-04+)
├── www/
│   └── styles.css           # asset location established only
├── docs/                    # vision, architecture, assumptions, development, sprints
├── renv/                    # project-local environment (locked, R00.2)
├── DESCRIPTION              # minimal R project metadata (R00.3, see Section 7)
├── renv.lock                # authoritative dependency record (unchanged in R00.3)
├── .Rprofile / .gitignore / LICENSE / README.md

```

**What actually exists:** directories, layer `README.md` files, a placeholder `www/styles.css`, and `DESCRIPTION`. Intended source files (`smallworld.R`, `agent_si.R`, `mathematical_si.R`, `app.R`, `ui.R`, `server.R`, module files, test files) are documented as future work and are not created — Git does not track empty directories, and R00.3 creates no artificial empty stubs.

## 3. Layer Responsibilities and Directory Map

| Directory | Responsibility | Must Never Contain |
| --- | --- | --- |
| `app/` | Shiny composition: startup, UI composition, server coordination, module integration | simulation algorithms, math, graph generation |
| `app/modules/` | User-facing modules: network, simulation, comparison, learning | computational algorithms; cross-module internals |
| `R/domain/` | Concepts: `Experiment`, `Population`, `Results`; validated plain-R structures | Shiny, simulation, persistence |
| `R/network/` | Network construction and operations (`WS(N, K, p)` in v0.1.0) | UI state, simulation logic, presentation |
| `R/simulation/` | Two independent SI engines: agent-based and aggregate mathematical | merged/generic engine, Shiny, analysis |
| `R/analysis/` | Metrics, trajectory alignment, ABM-vs-mathematical comparison | simulation execution or ownership |
| `R/services/` | Experiment orchestration, export coordination | duplicated domain/computation logic |
| `R/validation/` | Central input and configuration validation | scattered per-module validators |
| `tests/testthat/` | Test organization (`test-<topic>.R` mirroring `R/`) | application or simulation code |
| `experiments/` | Reproducible experiment examples and saved artifacts | databases, fabricated datasets |
| `www/` | Static application assets | styling frameworks, design systems |
| `docs/` | Vision, architecture, assumptions, development, sprint records | source code |

### 3.1 Application Layer — `app/`

Future home of `app.R` (entry point), `ui.R` (composition), `server.R` (coordination), and `app/modules/` (`network`, `simulation`, `comparison`, `learning`). The application layer calls into `R/`; it never implements modelling logic. Skeleton and behavior are R00.5 scope.

### 3.2 Domain Layer — `R/domain/`

Defines `Experiment`, `Population`, and `Results` as validated plain-R structures. No S3/S4/R6 hierarchy without justification. Never coupled to Shiny. Evolves from RIPPLE-01.

### 3.3 Network Layer — `R/network/`

Owns graph construction (`R/network/smallworld.R`, RIPPLE-01) and graph operations. Parameter bounds ($N \ge 3$, $K$ even with $K < N$, $p \in [0, 1]$) are defined in `docs/MODEL_ASSUMPTIONS.md`. Independent of UI and presentation.

### 3.4 Simulation Layer — `R/simulation/`

Two engines, two files, two milestones: `agent_si.R` (RIPPLE-02) steps discrete stochastic transmission over explicit graphs; `mathematical_si.R` (RIPPLE-03) evaluates $dI/dt = \beta \cdot S \cdot I / N$. Never merged, never assumed equivalent. Each independently testable, with no Shiny dependency.

### 3.5 Analysis Layer — `R/analysis/`

Interprets outputs: metrics (`metrics.R`), aligned trajectories and ABM-vs-mathematical comparison (`comparison.R`), RIPPLE-04. Never executes simulations.

### 3.6 Services Layer — `R/services/`

Coordinates operations across layers: experiment orchestration (`experiment_service.R`), export (`export_service.R`), RIPPLE-04/05. Coordinates; never duplicates.

### 3.7 Validation Layer — `R/validation/`

Single home for input and configuration validation (`validators.R`, future): population size, network parameters, seed count, beta, duration, experiment configuration. No duplicated per-module validators.

### 3.8 Tests, Experiments, Assets

* `tests/testthat/` — conventions recorded; `testthat` harness configuration is R00.4 scope.
* `experiments/` — reproducible artifacts from RIPPLE-04; parameters plus PRNG seeds, no databases.
* `www/` — `styles.css` establishes the asset location; UI design is R00.5+.

## 4. Dependency Direction and Architectural Boundaries

```text
             Shiny Application (app/)
                    |
                    v
             Application Services (R/services/)
                    |
          +---------+----------+
          |         |          |
          v         v          v
       Domain    Simulation  Analysis      (R/domain, R/simulation, R/analysis)
          |         |          |
          +---------+----------+
                    |
                 Network               (R/network/)

```

`R/validation/` is cross-cutting: any layer validates through it rather than duplicating logic. This diagram is conceptual — it grants no permission for circular imports or tight coupling.

**Mandatory boundary rules:**

* Computational layers (`R/domain`, `R/network`, `R/simulation`, `R/analysis`, `R/services`, `R/validation`) must not depend on Shiny. Shiny exists only in `app/`.
* Simulation engines stay independently testable; engine tests never require a running Shiny app.
* Network generation never depends on UI state.
* Analysis never owns or executes simulation.
* Services coordinate; they never duplicate domain or computational logic.
* Domain concepts never couple to presentation details.
* UI modules communicate only through explicit application-level interfaces; no cross-module internals.
* No circular dependencies. No dependency-injection framework or service container without demonstrated need.

## 5. How the Architecture Supports the Hybrid Simulation Design

* **Separate engine homes** (`R/simulation/agent_si.R` vs `mathematical_si.R`) make the no-false-equivalence principle structural: the two paradigms cannot collapse into one file.
* **Shared contracts, separate code:** both engines consume the same experiment definition (`R/domain/`) and produce comparable result structures, but share no implementation.
* **Comparison as a first-class layer** (`R/analysis/comparison.R`) exists precisely because the engines differ — aligning stochastic network trajectories against deterministic curves is the core educational comparison.
* **Shiny isolation** guarantees both engines are reproducible and testable outside the UI, so classroom demonstrations and automated tests exercise identical code paths.

## 6. Implementation Status Boundary

| Layer / Component | Planned Milestone | Current State (R00.3) |
| --- | --- | --- |
| Repository baseline, vision, assumptions | R00.1 (done) | Complete |
| R runtime and `renv` environment | R00.2 (done) | Complete |
| Project structure and layer scaffolding | R00.3 (this sprint) | In review |
| Test framework and organization | R00.4 | Not implemented (conventions recorded) |
| Shiny application skeleton | R00.5 | Not implemented (structure documented) |
| Engineering integration verification | R00.6 | Not implemented |
| Domain structures | RIPPLE-01 | Not implemented |
| Watts–Strogatz generator | RIPPLE-01 | Not implemented |
| Agent-based SI engine | RIPPLE-02 | Not implemented |
| Mathematical SI engine | RIPPLE-03 | Not implemented |
| Comparative metrics and analysis | RIPPLE-04 | Not implemented |
| Interactive laboratory | RIPPLE-05 | Not implemented |
| Showcase release | RIPPLE-06 | Not implemented |

## 7. R00.3 Structural Notes and Refinements

* **Standalone validation layer (`R/validation/`):** the R00.1 model placed parameter validation inside Application Services. R00.3 establishes it as its own layer so validation is centralized and never duplicated across modules.
* **Domain/network separation (`R/domain/` vs `R/network/`):** the R00.1 model rendered these as one block. Separate directories make the dependency direction in Section 4 explicit and keep graph generation free of domain and UI coupling.
* **Shiny module directory (`app/modules/`):** `network`, `simulation`, `comparison`, and `learning` responsibilities receive dedicated module files so computational code never migrates into UI components.
* **`DESCRIPTION`:** a minimal project metadata file (package name, MIT license, R version floor, approved imports) was added in R00.3. It has no effect on `renv.lock`, which remains the authoritative dependency record under `snapshot.type: "all"`.
* **Milestone table alignment:** the R00.1 status table predated the current plan; Section 6 now reflects the authoritative roadmap (testing → R00.4, Shiny skeleton → R00.5, integration → R00.6, simulation → RIPPLE-01+).

No simulation semantics, modelling assumptions, technology stack, or dependency versions were changed in R00.3.

## 8. Architectural Decision Records (ADR) Protocol

Any structural change to model interfaces, layer separation, dependency usage, or simulation semantics requires a formal ADR document located in `docs/proposals/ADR-XXXX-<title>.md`.

No contributor or engineer is authorized to bypass this process or silently re-architect RIPPLE.

```