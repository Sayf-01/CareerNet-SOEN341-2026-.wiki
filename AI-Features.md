# AI Features

We built two AI features. Both have a **fake mode** that works with no key (used by tests, CI and demos) and a **real mode** that calls Google Gemini.

## 1. Resume feedback
- **Problem:** job seekers do not know what to improve in their resume.
- **How to use it:** on the Profile page, choose a resume and ask for feedback (`POST /api/v1/resumes/{id}/feedback`).
- **Output:** strengths, improvements and a summary.
- **Settings:** `AI_FEEDBACK_MODE` (`fake` by default or `real`), `AI_API_KEY`, `AI_MODEL` in `.env`. Keys are never committed.
- **Safety:** resumes under 50 characters are refused before the AI is called; the prompt treats the resume as data, so instructions hidden in it are ignored; if the AI is down the user gets a clear 503.

## 2. Job matching (recommended jobs)
- **Problem:** job seekers do not know which jobs fit their skills.
- **How to use it:** the recommended jobs panel on the dashboard (`GET /api/v1/jobs/recommendations`).
- **Output:** up to 5 jobs with a score (0 to 100) and a short reason.
- **Safety:** an AI match is kept only if its reason uses words found in both the profile and the job (added in PR #245); empty profiles are refused before the AI is called; if the AI fails, the app falls back to keyword matching and says so.

## How we validated them
- 20 automated tests run in CI in fake mode.
- A real Gemini run was done by hand on Dec 2: 13 of 14 cases passed. In the last one (a profile with only "SQL" and "Power BI") the safeguards rejected every AI match and the app showed keyword results.
- Full details: [AI Feature Validation](https://github.com/Sayf-01/CareerNet-SOEN341-2026-/blob/main/Documentation/AI%20Feature%20Validation.md) and [AI Validation Results](https://github.com/Sayf-01/CareerNet-SOEN341-2026-/blob/main/Documentation/AI%20Validation%20Results.md).
- Each member's AI use is logged in [AI_Doc](https://github.com/Sayf-01/CareerNet-SOEN341-2026-/tree/main/AI_Doc).
