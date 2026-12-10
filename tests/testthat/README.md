# Test Organization (`tests/testthat/`)

> **Status:** R00.3 scaffolding only — no tests, no harness.

## Conventions for R00.4 and Beyond

- **File Naming:** Test files are named `test-<topic>.R`, mirroring the `R/` layer under test (e.g., `test-smallworld.R` for `R/network/smallworld.R`).
- **Fixtures & Helpers:** Shared fixtures and helpers will live in `helper.R` / `setup.R`, introduced by the R00.4 testing foundation.
- **Framework:** `testthat` 3.3.2, pinned in `renv.lock`.
- **Engine Isolation:** The simulation engines must remain independently testable; engine tests must not require a running Shiny application.

---

*Note: The `testthat` harness configuration is R00.4 scope. No tests exist yet.*