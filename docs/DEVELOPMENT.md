# RIPPLE Development Guide

## 1. Overview and Engineering Philosophy

RIPPLE is an interactive information diffusion laboratory built primarily in **R**, utilizing **Shiny** for exploration and reactive visualization. To ensure long-term stability, reproducibility, and collaborative rigor, all development adheres to strict engineering conventions, test-driven validation, and local dependency management.

---

## 2. R Development Environment & Tooling

### 2.1 R Runtime Requirements

* **R Version:** R `>= 4.4.0` (Verified on R `4.6.2` 64-bit UCRT Windows/POSIX).
* **Executables:** Ensure `R.exe` and `Rscript.exe` are accessible on your system or user `PATH`.
* **Standard Verification:**

  ```powershell
  Rscript.exe -e "cat(R.version.string, '\n')"

```

### 2.2 Recommended Development Editors

* **Visual Studio Code (Recommended Default):**
* **Extension:** `REditorSupport.r` (R language server, syntax, IntelliSense).
* **Terminal:** Integrated PowerShell / Bash terminal automatically activates `renv` when starting an R session.


* **RStudio Desktop (Alternative):**
* Fully supported. Open `ripple` as an existing directory project. `.Rprofile` will automatically activate the local `renv` library.



---

## 3. Dependency Management with `renv`

RIPPLE uses `renv` to maintain isolated, deterministic, and reproducible project-local package libraries.

### 3.1 Architecture of `renv` in RIPPLE

* **`.Rprofile`:** Automatically executes `source("renv/activate.R")` whenever an R session starts in the project root.
* **`renv.lock`:** The declarative lockfile recording exact package versions, hashes, and CRAN repository endpoints.
* **`renv/settings.json`:** Configured with `"snapshot.type": "all"` to capture explicitly installed core dependencies and tools.
* **`renv/library/`:** The project-local package library (strictly ignored by Git in `.gitignore`).

### 3.2 Approved Initial Dependency Set (`v0.1.0`)

| Package | Domain / Responsibility | Approved Version |
| --- | --- | --- |
| `shiny` | Reactive user interface & web server | `1.15.0+` |
| `igraph` | Network generation (Watts–Strogatz) & graph algorithms | `2.3.4+` |
| `ggplot2` | Statistical diffusion plotting & curve comparison | `4.0.5+` |
| `dplyr` | Tabular data transformation & simulation metrics | `1.2.1+` |
| `testthat` | Automated unit, regression, and property testing | `3.3.2+` |
| `renv` | Project environment & dependency lockfile management | `1.3.1+` |

### 3.3 Developer Dependency Workflows

#### A. Initial Project Onboarding (Restoring Dependencies)

When cloning RIPPLE on a new machine or environment:

```powershell
# Open project root and restore packages recorded in renv.lock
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

#### D. Global vs Project-Local Dependency Isolation

* Never rely on global user package libraries.
* Always execute scripts within the project root where `renv` is active (`.libPaths()` pointing to `renv/library/...`).

---

## 4. Git Workflow & Branch Strategy

We follow a modified GitHub Flow with strict branch protections on `main`.

* **`main`:** Protected. Production-ready, passing all tests and ADR audits. Direct commits and force pushes are blocked.
* **Feature / Task Branches:**
* `feat/<milestone>-<description>`
* `fix/<issue-id>-<description>`
* `chore/<milestone>-<description>`
* `docs/<topic>-<description>`



---

## 5. Commit Standards (Conventional Commits)

**Format:** `<type>(<scope>): <short summary>`

**Types:**

* **`feat`:** New feature or simulation capability.
* **`fix`:** Bug fix in algorithms or UI.
* **`docs`:** Documentation only.
* **`test`:** Adding or refactoring test suites.
* **`chore`:** Build scripts, dependencies, configuration updates.
* **`refactor`:** Code reorganization without behavioral change.

---

## 6. Architecture Decision Records (ADR) Protocol

Before making material architectural changes:

1. Create `docs/proposals/ADR-XXXX-<title>.md`.
2. Follow standard structure (Context, Problem, Alternatives, Proposed Decision, Consequences).
3. Submit for Project Lead review.

```