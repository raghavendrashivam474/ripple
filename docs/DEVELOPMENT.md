# RIPPLE Development Guide

## 1. Overview and Engineering Philosophy

RIPPLE is an educational computational modelling platform built primarily in **R**, utilizing **Shiny** for exploration and reactive visualization. To ensure long-term stability, reproducibility, and collaborative rigor, all development adheres to strict engineering conventions, test-driven validation, and local dependency management.

---

## 2. Project Directory Structure and Source Organization Conventions

RIPPLE organizes code into strictly separated architectural layers. Follow these conventions whenever authoring new source files:

```text
ripple/
├── app/                  # Shiny presentation layer (UI, server, app.R)
│   └── modules/          # User-facing Shiny modules (network, sim, comparison, learning)
├── R/                    # Reusable, Shiny-independent computational and domain logic
│   ├── domain/           # Core domain entities (Experiment, Population, Results)
│   ├── network/          # Network generators and graph operations (Watts-Strogatz)
│   ├── simulation/       # Independent simulation engines (Agent-based SI, Math SI)
│   ├── analysis/         # Metrics, trajectory alignment, comparative analysis
│   ├── services/         # Application services (orchestration, export coordination)
│   └── validation/       # Central input, configuration, and parameter validators
├── tests/
│   └── testthat/         # Automated unit, regression, and property tests
├── experiments/          # Reproducible experiment configurations and outputs
├── www/                  # Static assets (CSS, images)
├── docs/                 # Architectural, model, vision, and sprint documentation
├── DESCRIPTION           # R package metadata and dependency declarations
├── renv.lock             # Deterministic dependency lockfile
└── .Rprofile             # Project startup and renv activation hook

```

### 2.1 Where New Files Belong

| If you are implementing... | Target Directory | File Naming Convention | Rules & Constraints |
| --- | --- | --- | --- |
| Domain entity / data contract | `R/domain/` | `<entity>.R` (e.g. `experiment.R`) | Plain R structures; no Shiny dependencies; no heavy S3/S4/R6 without justification. |
| Network generation / graph algorithm | `R/network/` | `<topology>.R` (e.g. `smallworld.R`) | Independent of UI and simulation; bounds defined in `MODEL_ASSUMPTIONS.md`. |
| Simulation algorithm (ABM) | `R/simulation/` | `agent_<model>.R` (e.g. `agent_si.R`) | Discrete stochastic stepping over explicit graphs; independently testable outside Shiny. |
| Simulation algorithm (Mathematical) | `R/simulation/` | `mathematical_<model>.R` (e.g. `mathematical_si.R`) | Continuous/compartmental differential equation solver; never merged with ABM engine. |
| Metrics, curves, comparison | `R/analysis/` | `<analysis_type>.R` (e.g. `metrics.R`, `comparison.R`) | Operates on simulation output; does not execute or own simulations. |
| Cross-layer workflow coordination | `R/services/` | `<name>_service.R` (e.g. `experiment_service.R`) | Coordinates domain/sim/analysis; never duplicates their algorithmic logic. |
| Input / parameter validator | `R/validation/` | `validators.R` | Centralized parameter bounds checks; do not scatter ad-hoc validation across UI modules. |
| Shiny UI / server module | `app/modules/` | `<name>_module.R` (e.g. `network_module.R`) | Standard Shiny module UI + server pair; no direct computational algorithms inside module. |
| Shiny top-level composition | `app/` | `app.R`, `ui.R`, `server.R` | Top-level wiring; delegates computation to `R/` layers. |
| Automated unit / property tests | `tests/testthat/` | `test-<module>.R` (e.g. `test-smallworld.R`) | Uses `testthat`; mirrors `R/` layer structure; engine tests must run headlessly. |
| Reproducible experiment artifact | `experiments/` | `<experiment_name>.json` / `.R` | Parameter vectors and PRNG seeds; fully reproducible without external databases. |
| Static styling / assets | `www/` | `styles.css`, `<asset>.<ext>` | Lightweight CSS; avoid monolithic CSS frameworks without ADR. |

### 2.2 Boundary Invariants

* **Shiny Isolation:** No file inside `R/` may import or call `shiny`, use reactive values, or rely on UI session objects.
* **Engine Independence:** `R/simulation/agent_si.R` and `R/simulation/mathematical_si.R` are strictly independent engines.
* **Validation Centralization:** All parameter bounds checking belongs in `R/validation/`.
* **Analysis Separation:** `R/analysis/` only consumes completed simulation results; it never initiates runs.

---

## 3. R Development Environment & Tooling

### 3.1 R Runtime Requirements

* **R Version:** `R >= 4.4.0` (Verified on R 4.6.2 64-bit UCRT Windows/POSIX).
* **Executables:** Ensure `R.exe` and `Rscript.exe` are accessible on your system or user `PATH`.
* **Standard Verification:**

```powershell
Rscript.exe -e "cat(R.version.string, '\n')"

```

### 3.2 Recommended Development Editors

* **Visual Studio Code (Recommended Default):**
* **Extension:** `REditorSupport.r` (R language server, syntax, IntelliSense).
* **Terminal:** Integrated PowerShell / Bash terminal automatically activates `renv` when starting an R session.


* **RStudio Desktop (Alternative):**
* Fully supported. Open `ripple` as an existing directory project. `.Rprofile` will automatically activate the local `renv` library.



---

## 4. Dependency Management with `renv`

RIPPLE uses `renv` to maintain isolated, deterministic, and reproducible project-local package libraries.

### 4.1 Architecture of `renv` in RIPPLE

* `.Rprofile`: Automatically executes `source("renv/activate.R")` whenever an R session starts in the project root.
* `renv.lock`: The declarative lockfile recording exact package versions, hashes, and CRAN repository endpoints.
* `renv/settings.json`: Configured with `"snapshot.type": "all"` to capture explicitly installed core dependencies and tools.
* `renv/library/`: The project-local package library (strictly ignored by Git in `.gitignore`).

### 4.2 Approved Initial Dependency Set (v0.1.0)

| Package | Domain / Responsibility | Approved Version |
| --- | --- | --- |
| `shiny` | Reactive user interface & web server | `1.15.0+` |
| `igraph` | Network generation (Watts–Strogatz) & graph algorithms | `2.3.4+` |
| `ggplot2` | Statistical diffusion plotting & curve comparison | `4.0.5+` |
| `dplyr` | Tabular data transformation & simulation metrics | `1.2.1+` |
| `testthat` | Automated unit, regression, and property testing | `3.3.2+` |
| `renv` | Project environment & dependency lockfile management | `1.3.1+` |

### 4.3 Developer Dependency Workflows

#### A. Initial Project Onboarding (Restoring Dependencies)

When cloning RIPPLE on a new machine or environment:

```powershell
Rscript.exe -e "renv::restore()"

```

#### B. Installing a New Approved Dependency

1. Verify architectural approval (submit ADR if introducing a new framework or major utility).
2. Install package into local `renv` environment:

```powershell
Rscript.exe -e "renv::install('package_name')"

```

3. Test that package loads cleanly:

```powershell
Rscript.exe -e "library(package_name)"

```

4. Update `renv.lock` and commit the modified lockfile:

```powershell
Rscript.exe -e "renv::snapshot(type = 'all')"

```

#### C. Checking Environment Status

To check if the local library is in sync with `renv.lock`:

```powershell
Rscript.exe -e "renv::status()"

```

---

## 5. Git Workflow & Branch Strategy

We follow a modified GitHub Flow with strict branch protections on `main`.

* **`main`:** Protected. Production-ready, passing all tests and ADR audits. Direct commits and force pushes are blocked.
* **Feature / Task Branches:**
* `feat/<milestone>-<description>`
* `fix/<issue-id>-<description>`
* `chore/<milestone>-<description>`
* `docs/<topic>-<description>`



---

## 6. Commit Standards (Conventional Commits)

**Format:** `<type>(<scope>): <short summary>`

**Types:**

* `feat`: New feature or simulation capability.
* `fix`: Bug fix in algorithms or UI.
* `docs`: Documentation only.
* `test`: Adding or refactoring test suites.
* `chore`: Build scripts, dependencies, configuration updates.
* `refactor`: Code reorganization without behavioral change.

---

## 7. Architecture Decision Records (ADR) Protocol

Before making material architectural changes:

1. Create `docs/proposals/ADR-XXXX-<title>.md`.
2. Follow standard structure (Context, Problem, Alternatives, Decision, Rationale, Consequences).
3. Submit for Project Lead review.

```