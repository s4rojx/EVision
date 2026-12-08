# Security policy

## Reporting a vulnerability

Do not open a public issue for a suspected vulnerability or exposed credential.
Contact the repository owner privately through GitHub, then include the affected
file or endpoint, reproduction steps, and the potential impact.

If a credential may have been committed, revoke or rotate it first. Removing a
file in a later commit does not remove it from Git history.

## Local secrets

- Copy `.env.example` to `.env` for Docker Compose overrides.
- Keep `backend/.env`, `frontend/.env`, and `frontend/.env.local` uncommitted.
- Supabase anon keys are intended for client use, but service-role keys and all
  provider/API credentials must remain server-side and must never enter the
  frontend bundle.
- The default database password in the example file is for local development
  only; set a strong value for any shared or deployed environment.

Before pushing, inspect staged files with `git diff --cached` and run:

```powershell
git grep -n -I -E "(BEGIN (RSA|OPENSSH|EC) PRIVATE KEY|ghp_[A-Za-z0-9]+|AKIA[0-9A-Z]{16})" -- ':!package-lock.json'
```
