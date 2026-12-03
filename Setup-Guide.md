# Setup Guide

## Backend (from `backend/`)
1. `python3 -m venv .venv` then `source .venv/bin/activate`
2. `pip install -r requirements.txt`
3. Create `.env` (copy `.env.example`) with `DATABASE_URL`, `JWT_SECRET_KEY` and `CORS_ORIGINS=http://localhost:5173`. **Never commit this file.**
4. Optional AI settings: `AI_FEEDBACK_MODE` (`fake` by default), `AI_API_KEY`, `AI_MODEL`. Leave the key empty to use fake mode.
5. Sample data (safe to run twice): `python -m scripts.seed_jobs` and `python -m scripts.seed_demo_data`
6. Run: `uvicorn App.main:app --reload` (API docs at http://localhost:8000/docs)

## Frontend (from `frontend/`)
1. `npm install`
2. Optional `.env`: `VITE_API_BASE_URL=http://localhost:8000` (this is the default)
3. `npm run dev` (http://localhost:5173)

## Demo accounts
After the seed scripts: `demo.recruiter@example.com` and `demo.seeker@example.com`, password `DemoPass123!`.

## Run the tests
- Backend: `pytest` from `backend/`
- Frontend: `npm test`, `npm run lint` and `npm run build` from `frontend/`
See [[Testing and CI]].
