# Testing and CI

## Tests
- **Backend (Pytest):** unit and API tests on an in-memory SQLite database, in `backend/tests/` (authentication, jobs, applications, recruiter, notifications, AI features, job alerts and more)
- **Frontend (Vitest):** component and page tests next to the code
- **AI validation tests:** `backend/tests/ai_validation/` (20 fake-mode tests plus a hand-run real-mode script)
- **Acceptance tests:** [Acceptance Test Results](https://github.com/Sayf-01/CareerNet-SOEN341-2026-/blob/main/Documentation/Sprint%204/Acceptance%20Test%20Results.md)
- **Coverage and how to run:** [TESTING.md](https://github.com/Sayf-01/CareerNet-SOEN341-2026-/blob/main/Documentation/TESTING.md)

## CI pipeline (`.github/workflows/ci.yml`)
| Job | What it does |
|---|---|
| backend | Installs dependencies, runs Pytest with coverage |
| frontend | Installs, runs lint, build and Vitest with coverage |
| sonarcloud | Analyses the code and the coverage reports |
It runs on every pull request and every push to `main`.

## Static analysis
- **SonarCloud** reports bugs, vulnerabilities, code smells and coverage; ESLint checks the frontend; PyLint was run on the backend (score 8.22 before fixes, about 8.3 after).
- Findings, how we triaged them and what was fixed: [Sprint 4 Report](https://github.com/Sayf-01/CareerNet-SOEN341-2026-/blob/main/Documentation/Static%20Analysis/Sprint%204%20Report.md)
- Example fixed issue: SonarCloud regex warnings in the frontend (PR #243).

## A failure we fixed
SonarCloud reported low coverage on the job alerts migration because the coverage report listed it under a different path than the scanner expected. We fixed the path rewrite in `ci.yml` and the quality gate passed (PR #265).
