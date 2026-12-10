# RIPPLE — High-Level Architecture

> **Release Target:** v0.1.0 — The First Propagation Laboratory  
> **Status:** Planned Architecture (Baseline Bootstrap Phase)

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

## 2. Planned Layer Responsibilities

```text
┌────────────────────────────────────────────────────────────────────────┐
│                      Presentation Layer (Shiny)                        │
│               UI Inputs │ Reactive Outputs │ Visualizations             │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ Calls
┌───────────────────────────────────▼────────────────────────────────────┐
│                       Application Services                             │
│       Experiment Orchestration │ Parameter Validation │ State Cache    │
└───────────────────┬───────────────────────────────┬────────────────────┘
                    │ Coordinates                   │ Coordinates
┌───────────────────▼──────────────┐ ┌──────────────▼────────────────────┐
│      Simulation Engines          │ │     Analysis & Comparison         │
│  - Agent-Based SI Engine         │ │  - Time-series curve alignment    │
│  - Aggregate Mathematical SI     │ │  - Saturation velocity & peak     │
└───────────────────┬──────────────┘ └───────────────────────────────────┘
                    │ Operates on
┌───────────────────▼────────────────────────────────────────────────────┐
│                Domain Layer & Network Generation                       │
│     Graph Entities │ Node States │ Watts–Strogatz Small-World         │
└────────────────────────────────────────────────────────────────────────┘

```

### Layer Details

* **Domain Layer:** Contains core data structures representing network graphs, node states (`SUSCEPTIBLE`, `INFORMED`), infection histories, and immutable simulation run configurations.
* **Network Generation:** Houses deterministic and stochastic graph generators (Watts–Strogatz algorithm in `v0.1`). Validates parameter bounds ($N \ge 3$, $K$ even and $K < N$, $p \in [0, 1]$).
* **Simulation Engines:**
* `engine_abm_si`: Steps through discrete time intervals $t = 0, \dots, T_{\max}$, evaluating transmission probability $\beta$ across active edges.
* `engine_math_si`: Evaluates analytical or numerical solutions for $\frac{dI}{dt} = \beta \frac{S \cdot I}{N}$.


* **Analysis & Comparison:** Takes raw outputs from both engines, computes summary metrics ($t_{50\%}$, $t_{90\%}$, peak adoption rate), and aligns temporal vectors for direct visualization.
* **Application Services:** Orchestrates end-to-end experiment runs, handles random seed preservation for reproducibility, and manages cached runs.
* **Shiny Presentation Layer:** Pure presentation. Exposes input sliders for experimental variables, reactive network visualization canvases, comparative time-series plots, and step-by-step pedagogical walkthroughs.

## 3. Implementation Status Boundary

| Layer / Component | Planned Status (`v0.1.0`) | Current State (`R00.1`) |
| --- | --- | --- |
| Domain Structures | Planned (`R00.4`) | Not Implemented |
| Watts–Strogatz Generator | Planned (`R00.4`) | Not Implemented |
| ABM Simulation Engine | Planned (`R00.4`) | Not Implemented |
| Math SI Simulation Engine | Planned (`R00.4`) | Not Implemented |
| Comparative Metrics | Planned (`R00.5`) | Not Implemented |
| Shiny Presentation (UI/Server) | Planned (`R00.6`) | Not Implemented |
| Repository Baseline & Specs | Current (`R00.1`) | In Progress / Active |

## 4. Architectural Decision Records (ADR) Protocol

Any structural change to model interfaces, layer separation, dependency usage, or simulation semantics requires a formal ADR document located in `docs/proposals/ADR-XXXX-<title>.md`.

No contributor or engineer is authorized to bypass this process or silently re-architect RIPPLE.

```