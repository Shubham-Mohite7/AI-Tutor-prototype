# Contributing to AI-Tutor-prototype

Thank you for contributing! We welcome bug fixes, documentation updates, tests, and feature improvements.

## Local Setup

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/Shubham-Mohite7/AI-Tutor-prototype.git
   cd AI-Tutor-prototype
   ```
2. Copy `.env.example` to `.env` and fill in the required local settings.
3. Follow `backend/README.md` for running the FastAPI backend (`backend/app/main.py`).

## Project Structure

- `backend/app/api/routes/tutor.py` — Tutor API routes
- `backend/app/services/` — AI explanation and quiz services (`ai_service.py`, `true_false_service.py`)
- `backend/app/models/schemas.py` — Pydantic request/response schemas
- `.github/workflows/ci.yml` — Automated CI checks

## Pull Request Guidelines

1. Create a focused branch from `main` (e.g., `fix/schema-validation`, `docs/env-guide`).
2. Keep PRs small and single-purpose.
3. Do not commit secrets or `.env` files.
4. Link related issues in the PR description (e.g., `Closes #123`).

If you find this project helpful, feel free to star the repository!
