# Workflow and Reviews

## Branching (GitHub Flow)
`main` is always working. Every task gets a branch named after it (for example `feature/JA-1-saved-searches-table`, `test/YO-12-backend-gaps`, `docs/SA-31-sprint4-report`). Nobody commits to `main` directly.

## Pull requests
1. Create an issue and assign it to a sprint milestone.
2. Branch from `main`, do the work with tests.
3. Open a pull request that says what changed and links the issue (`Closes #123`).
4. A teammate reviews it (not the author).
5. Merge only with **one approval from someone other than the author and all checks green**.

## Review checklist (six points)
Correctness, maintainability, security, performance, tests, documentation.

## Reviewer pairs
Lamees reviews Kaila, Youssef reviews Lamees, Kaila reviews Youssef, Krish reviews Dany, Dany reviews Krish.

## Issues, stories and tasks
A user story issue is broken into task issues, each with a prefix for its owner and number (for example JA-1 to JA-5 for the job alerts story). Sprint labels (`sprint-3`, `sprint-4`), area labels (`backend`, `frontend`, `database`) and `testing`, `static analysis`, `acceptance-test` and `documentation` labels are used.

## Meeting minutes
Kept in [Documentation/Meeting Minutes](https://github.com/Sayf-01/CareerNet-SOEN341-2026-/tree/main/Documentation/Meeting%20Minutes), including the Sprint 4 kickoff and mid-sprint meetings.
