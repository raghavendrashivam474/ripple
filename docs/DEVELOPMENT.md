# RIPPLE — Engineering & Contribution Guide

> **Project Identity:** An Interactive Information Diffusion Laboratory  
> **Milestone Target:** `v0.1.0` — The First Propagation Laboratory  
> **Governance Model:** Practical, solo-led open-source engineering standards

---

## 1. Engineering Principles

1. **R-Native Engineering:** Idiomatic, clean R code structured with reproducible dependency isolation (`renv`).
2. **Transparent Mathematical Assumptions:** Models must state all parameters, update orderings, and boundary conditions explicitly.
3. **Reproducibility:** Every stochastic routine must accept an explicit PRNG seed and yield identical results across runs.
4. **Separation of Concerns:** Strict decoupling between core simulation logic, comparative analytics, and Shiny UI/server code.
5. **Deterministic Testing:** All core domain logic and numerical routines must be covered by unit tests using `testthat`.
6. **Controlled Evolution:** No scope creep or unapproved architectural redesigns.

---

## 2. Git Workflow & Branch Strategy

RIPPLE uses a structured branch model tailored for verifiable, traceable progress:

* **Primary Branch (`main`):**
  * Represents the stable, integrated baseline.
  * Direct substantive commits and force-pushes (`git push --force`) to `main` are prohibited.
  * Integration into `main` occurs via Pull Requests or explicit integration merges after verification.

* **Feature & Task Branches:**
  * All active work must occur on dedicated branches branching off `main`.
  * Branch naming conventions:
    * `feat/<short-description>`: New functional features or simulation capabilities.
    * `fix/<short-description>`: Bug fixes or model correction logic.
    * `docs/<short-description>`: Documentation, architecture records, or vision updates.
    * `refactor/<short-description>`: Code restructuring without functional behavior changes.
    * `test/<short-description>`: Test suite expansion or deterministic verification.
    * `chore/<short-description>`: Repository maintenance, dependencies, and configuration.

---

## 3. Commit Message Conventions

Commit messages must follow the [Conventional Commits](https://www.conventionalcommits.org/) format:

```text
<type>(<optional scope>): <imperative summary>

[optional detailed body explaining rationale and consequences]

[optional issue/task reference, e.g., Task: R00.1.2]

```

### Commit Types

* **`feat`:** A new feature or simulation capability.
* **`fix`:** A bug fix in simulation engines, models, or UI.
* **`docs`:** Documentation changes only.
* **`refactor`:** Code change that neither fixes a bug nor adds a feature.
* **`test`:** Adding missing tests or correcting existing tests.
* **`chore`:** Changes to build process, dependency configuration, or `.gitignore`.

## 4. Architectural Change Control Procedure

Contributors are strictly prohibited from silently altering RIPPLE's architectural design, public interfaces, or model assumptions.

### Procedure for Proposing Changes

If an architectural improvement or model modification is identified:

1. Do not implement the change prematurely.
2. Prepare an Architecture Decision Record (ADR) in markdown under:
`docs/proposals/ADR-XXXX-<short-description>.md`
3. Structure the ADR with:
* **Status:** Proposed
* **Context:** Current architecture and why this topic arises.
* **Problem:** Limitations or defects in the current design.
* **Considered Alternatives:** Other viable paths considered.
* **Proposed Decision:** The exact structural or behavioral modification.
* **Consequences & Trade-offs:** Positive, negative, and neutral impacts.
* **Migration Impact:** Affected modules, tests, and future milestones.


4. Submit the ADR to the Project Owner for formal review and decision.

## 5. Testing & Quality Expectations (Future Milestones)

When implementation begins in subsequent milestones (`R00.2+`):

* All graph generators, simulation engines, and analytics routines must reside under `R/`.
* Corresponding unit tests must reside under `tests/testthat/`.
* Every Pull Request must satisfy:
* Deterministic test execution passing cleanly (`devtools::test()`).
* No uncommitted artifacts or workspace dumps (`.RData`).
* Explicit seed reproducibility verified.



```