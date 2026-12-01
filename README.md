# Arrowstack Task Manager

Private task tracking with account registration, task CRUD, priorities, status, UTC deadlines, search, filters, pagination, and account summaries.

Full-stack internship Task 2, built with React, TypeScript, Express, PostgreSQL and Prisma. Every task operation checks ownership; versioned edits reject stale updates. Access tokens stay in browser memory and refresh credentials use HttpOnly cookies.

![Arrowstack Task Manager desktop view](docs/evidence/task-workflow-desktop.png)

[Mobile screenshot](docs/evidence/task-workflow-mobile.png) · [Current readiness](docs/submission-readiness.md) · [Verification](docs/testing.md) · [API documentation](docs/api-documentation.md)

## Run locally

Requires Node.js 24, npm and PostgreSQL 18. First create a separate database, a migration owner and a restricted runtime role using [database setup](docs/deployment.md). Each project uses its own database and credentials. A fresh clone contains no database data or private settings.

From the repository root in PowerShell:

```powershell
npm ci --prefix backend
npm ci --prefix frontend
if (-not (Test-Path backend/.env)) { Copy-Item backend/.env.example backend/.env }
if (-not (Test-Path backend/.env.migration)) { Copy-Item backend/.env.migration.example backend/.env.migration }
```

Edit the private files: set runtime `DATABASE_URL` and a random `JWT_SECRET` in `backend/.env`; set the owner connection as `MIGRATION_DATABASE_URL` in `backend/.env.migration`. Generate a secret privately with `node -e "console.log(require('node:crypto').randomBytes(64).toString('hex'))"`. Keep both files out of Git.

```powershell
cd backend
npm run db:generate
$env:DOTENV_CONFIG_PATH = '.env.migration'
npm run db:migrate
Remove-Item Env:DOTENV_CONFIG_PATH
```

Apply the runtime table grants in the [setup guide](docs/deployment.md), then run `npm run build` and `npm start` from `backend`. In a second terminal, from the repository root, run `npm run dev --prefix frontend`.

Open **http://127.0.0.1:5175**. The API uses port 3002; interactive API docs are at `http://127.0.0.1:5175/api/docs/`. Use `127.0.0.1` consistently. Register with a password of at least 12 characters; no default credentials exist. Backend development mode watches compilation, so restart the API after rebuilding changes.

## Verify and demonstrate

Follow the [verification guide](docs/testing.md) for quality checks, disposable PostgreSQL tests, browser workflows and all four dependency audits. Tests delete their target data: use a separate local database ending in `_test`.

Docker setup and native database permissions are in [deployment.md](docs/deployment.md). The Compose frontend uses port 8082. See the [demo guide](docs/demo-guide.md) for the presentation flow and the [LinkedIn draft](docs/linkedin-draft.md) for text awaiting a real recording/post link.

## Project guide

- [Architecture](docs/architecture.md), [requirements and scope](docs/requirements.md), and [API contract](docs/api-documentation.md).
- [Current security and test evidence](docs/evidence/20261201/README.md); [historical reports](docs/archive/README.md) retain their original dates and results.
- `backend/src`: API and authentication; `backend/prisma`: schema and migrations; `frontend/src`: interface; test directories and `scripts`: repeatable verification.

Short-lived access JWTs can remain valid for ten minutes after logout. Password recovery, email verification and MFA are outside this implementation, as are team sharing and reminders. Production HTTPS, shared rate limiting, monitoring, backups and independent security review remain operational work. This project is an internship demonstration; acceptance and production readiness are not claimed.

The intern is responsible for understanding and explaining the implementation. AI assistance was used for engineering review, security maintenance, documentation and verification; this repository does not claim unaided authorship. Recording, required disclosures and submission remain the owner's responsibility.
