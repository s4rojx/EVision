# Contributing to EVision

## Local setup

1. Copy `.env.example` to `.env` and change local-only values as needed.
2. Run `docker compose up --build` from the repository root, or use the
   frontend/backend instructions in `README.md`.
3. Do not commit `.env` files, database dumps, generated artifacts, or local
   dependency directories.

## Before opening a pull request

```powershell
git status --short
cd frontend
npm ci
npm run build
cd ..
cd backend
python -m pytest tests
cd ..
git diff --check
```

The GitHub Actions workflow also runs the frontend build and backend tests.
Keep pull requests focused and explain any configuration or migration changes.
