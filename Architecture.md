# Architecture

## Overview
A React frontend talks to a FastAPI backend over a REST API. The backend stores data in PostgreSQL (Neon cloud) through SQLAlchemy.

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Vite, React Router, Axios |
| Backend | Python, FastAPI |
| Database | PostgreSQL (Neon); SQLite in memory for tests |
| ORM and migrations | SQLAlchemy and Alembic |
| Tests | Pytest (backend), Vitest (frontend) |
| CI | GitHub Actions and SonarCloud |

## Repository layout
```
backend/         FastAPI app (App/), alembic/, tests/, scripts/
frontend/        React + Vite app (src/)
Documentation/   sprint documents, meeting minutes, testing guide, static analysis
AI_Doc/          personal AI logs and reports
.github/workflows/ci.yml   the CI pipeline
```

## Backend (backend/App)
- **routers:** auth, profile, resumes, jobs, applications, application status, application stats, notifications, recruiter, saved searches
- **models:** user, profile, resume file, job, application, notification, saved search
- **services:** AI feedback, AI matching, resume text reader, job candidates
- **schemas, crud, core:** request and response shapes, database access, settings and login helpers

## Frontend (frontend/src)
Pages, components, an API helper that adds the `/api/v1` prefix and the login token, and a context that holds the signed-in user. Pages that need a login use a protected route.

## Data flow example: apply for a job
1. The seeker opens a job and submits the form.
2. The frontend sends `POST /api/v1/applications` with the saved token.
3. The backend checks the user, the job and the resume, saves the application, and creates a notification for the recruiter.
4. The seeker sees the confirmation and the application in My applications.

## Job alerts
`saved_searches` stores each seeker's saved searches. When a recruiter creates a job, the backend finds seekers whose saved search matches and creates one notification each (type `job_alert`, linked to the job).
