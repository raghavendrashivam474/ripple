# Sprint Plan: R00.1 — Repository Bootstrap

> **Milestone:** RIPPLE-00 — Engineering Foundation  
> **Task:** R00.1 — Repository Bootstrap  
> **Release Target:** v0.1.0 — The First Propagation Laboratory  
> **Assigned Role:** Junior Software Engineer  
> **Project Owner:** Project Lead  
> **Status:** Execution / Verification  

---

## 1. Sprint Objective

Establish a clean, documented, and professionally governed Git repository for Project RIPPLE. This foundation establishes version control policies, dependency exclusion rules, licensing, architectural change control, and foundational documentation prior to computational implementation.

---

## 2. Sprint Backlog & Subtask Breakdown

| Task ID | Description | Primary Deliverable | Status |
| :--- | :--- | :--- | :--- |
| **R00.1.1** | Git Repository Initialization | Initialized Git repository on branch `main` | Completed |
| **R00.1.2** | R/Shiny/renv `.gitignore` | Root `.gitignore` preserving `renv.lock` & excluding build/session artifacts | Completed |
| **R00.1.3** | Professional Project README | Root `README.md` detailing identity, 3 pillars, hybrid architecture, and status | Completed |
| **R00.1.4** | Open-Source License | Root `LICENSE` (MIT License, Copyright (c) 2026 Raghavendra Singh) | Completed |
| **R00.1.5** | Git & Contribution Conventions | Documented workflow, branch conventions, and commit format in `DEVELOPMENT.md` | Completed |
| **R00.1.6** | Core Project Documentation Suite | Foundational docs under `docs/`: `PROJECT_VISION.md`, `ARCHITECTURE.md`, `MODEL_ASSUMPTIONS.md`, `DEVELOPMENT.md` | Completed |

---

## 3. Scope Boundaries & Constraints

* **Strictly In Scope:**
  * Git initialization and branch strategy.
  * Root governance and licensing files.
  * Comprehensive initial specifications in `docs/`.
  * Sprint planning documentation in `docs/sprints/R00.1/`.
* **Explicitly Out of Scope (Prohibited in R00.1):**
  * R package/environment initialization (`renv::init()`).
  * Dependency installation.
  * Test framework configuration (`testthat`).
  * Shiny application or UI code (`app.R`, `ui.R`, `server.R`).
  * Graph generation, ABM engine, or mathematical model implementation.

---

## 4. Acceptance Criteria Matrix

| ID | Acceptance Criterion | Verification Method | Status |
| :--- | :--- | :--- | :--- |
| **AC-01** | Existing repository state inspected before modification | Read-only CLI inspection recorded in Block 1 | Verified |
| **AC-02** | Existing files and history preserved | Root directory verified empty prior to initialization | Verified |
| **AC-03** | Git repository correctly initialized | Verified via `git status` | Verified |
| **AC-04** | `main` is the documented primary branch | Verified via `git branch --show-current` | Verified |
| **AC-05** | `.gitignore` tailored for R, Shiny, and renv | File verified, protects lockfile, ignores user/temp artifacts | Verified |
| **AC-06** | `README.md` accurately represents project | File verified, no premature claims or false badges | Verified |
| **AC-07** | `LICENSE` prepared and approved | Standard MIT License created with confirmed copyright | Verified |
| **AC-08** | Git workflow and conventions documented | Branching, Conventional Commits, and PR rules in `DEVELOPMENT.md` | Verified |
| **AC-09** | Initial project documentation complete & consistent | Vision, Architecture, Model Assumptions, and Development in `docs/` | Verified |
| **AC-10** | Architectural change control established | ADR process documented under `docs/DEVELOPMENT.md` | Verified |
| **AC-11** | No premature implementation of R00.2–R00.6 | Confirmed zero simulation code or renv lock files generated | Verified |
| **AC-12** | Repository state clean and reviewable | Verified via `git status` and staged diff review | Pending Commit |

---

## 5. Sprint Deliverables Summary

```text
ripple/
├── .gitignore
├── LICENSE
├── README.md
└── docs/
    ├── PROJECT_VISION.md
    ├── ARCHITECTURE.md
    ├── MODEL_ASSUMPTIONS.md
    ├── DEVELOPMENT.md
    └── sprints/
        └── R00.1/
            └── SPRINT_PLAN.md
```