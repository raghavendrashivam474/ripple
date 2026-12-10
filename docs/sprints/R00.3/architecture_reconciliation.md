# R00.3 — Architecture Reconciliation Notes

> **Assignment:** R00.3 — Project Architecture & Directory Scaffolding  
> **Baseline:** `db17380`  
> **Working Branch:** `feat/r00.3-project-architecture`  
> **Date:** 2026-12-10

---

## 1. Objective

Compare the approved R00.3 target structure (brief, Section 5) against the
actual repository and the layer model in `docs/ARCHITECTURE.md`, and determine
the minimal set of structural changes required — without silently altering any
existing convention.

## 2. Layer-to-Directory Reconciliation Map

| Approved R00.3 Path | Layer in Existing `docs/ARCHITECTURE.md` | Exists? | R00.3 Action |
| --- | --- | --- | --- |
| `app/` (`app.R`, `ui.R`, `server.R`) | Shiny Presentation Layer | No | Create with documented, non-functional scaffolding (implementation reserved for R00.5) |
| `app/modules/` (`network`, `simulation`, `comparison`, `learning`) | Presentation Layer; module separation not yet documented | No | Create with documented, non-functional scaffolding |
| `R/domain/` | Domain Layer (graph entities, node states, run configurations) | No | Create |
| `R/network/` | Network Generation (Watts-Strogatz) | No | Create (directory split from combined "Domain Layer & Network Generation" block) |
| `R/simulation/` | Simulation Engines (`engine_abm_si`, `engine_math_si`) | No | Create; two engines remain separate per the hybrid architecture |
| `R/analysis/` | Analysis & Comparison | No | Create |
| `R/services/` | Application Services (experiment orchestration, export) | No | Create |
| `R/validation/` | Currently described as "Parameter Validation" inside Application Services | No | Create as standalone layer per approved brief (Section 4 below) |
| `tests/testthat/` | Testing foundation (R00.4 milestone) | No | Create directory with documentation only; no `testthat` harness |
| `experiments/` | Not yet documented | No | Create with documentation only; no fabricated datasets |
| `www/styles.css` | Presentation assets | No | Create minimal placeholder stylesheet |
| `DESCRIPTION` | Not present (`renv` bare init in R00.2) | No | Pending DP-1 ruling |
| Root files (`.gitignore`, `.Rprofile`, `LICENSE`, `README.md`, `renv.lock`) | Governance / environment | Yes | Preserve in place — no moves, no renames |
| `docs/` tree | Governance documentation | Yes | Preserve in place; update `ARCHITECTURE.md`, `DEVELOPMENT.md`, `README.md` only as required by R03.4/R03.5 |

## 3. Existing File Placement

No existing tracked file requires relocation or renaming. The approved structure
is a strict superset of the current layout. Sprint history
(`docs/sprints/R00.1/`, `docs/sprints/R00.2/`) remains untouched; R00.3
artifacts are added under `docs/sprints/R00.3/`.

## 4. Approved Refinements Reflected in the New Structure

The R00.3 brief (an approved project-lead document) refines the R00.1 layer
model in three ways. These are treated as approved refinements, not
undocumented deviations, and will be described in the updated
`docs/ARCHITECTURE.md`:

- **Standalone validation layer (`R/validation/`):** input and configuration
  validation is centralized in its own layer rather than living inside
  Application Services, so validation logic is not duplicated across
  unrelated modules.
- **Domain/network directory separation (`R/domain/` vs `R/network/`):** the
  brief's conceptual dependency diagram places Network below Domain,
  Simulation, and Analysis; separate directories make that direction explicit
  and keep graph generation free of UI and domain coupling.
- **Shiny module directory (`app/modules/`):** user-facing responsibilities
  (`network`, `simulation`, `comparison`, `learning`) receive dedicated module files
  so computational code never migrates into UI components.

## 5. Roadmap Alignment

The implementation-status table in `docs/ARCHITECTURE.md` predates the current
milestone plan. During R03.4 the table will be updated to the roadmap defined
by the R00.3 brief: testing foundation (R00.4), Shiny skeleton (R00.5),
engineering integration (R00.6), Watts-Strogatz generation (RIPPLE-01),
agent-based SI (RIPPLE-02), aggregate mathematical SI (RIPPLE-03), comparative
analysis (RIPPLE-04), interactive laboratory (RIPPLE-05), showcase release
(RIPPLE-06).

## 6. Dependency Direction and Boundaries

The dependency model mandated by the brief (Section 8) is consistent with the
existing architecture's "Calls / Coordinates / Operates on" diagram, with two
clarifications that will be documented in R03.4:

- Computational layers (`R/domain`, `R/network`, `R/simulation`, `R/analysis`,
  `R/services`, `R/validation`) must not depend on Shiny.
- `R/analysis/` interprets simulation outputs; it never executes or owns the
  simulation engines.

No circular dependencies are introduced by the approved layout.

## 7. Reconciliation Conclusion

- The approved target structure is implementable purely additively.
- No protected file, tag, lockfile entry, or documented convention is altered.
- Two items require explicit project-lead ruling before implementation:
  DP-1 (`DESCRIPTION`) and DP-2 (ADR directory convention); see the
  reconnaissance report, Section 8.