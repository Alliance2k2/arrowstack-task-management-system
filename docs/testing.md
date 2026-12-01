# Verification guide

Use [current readiness](submission-readiness.md) for the latest observed results and [dated evidence](evidence/20261201/README.md) for logs. Historical reports are under [archive](archive/README.md).

## Quality checks

Install both applications with `npm ci --prefix backend` and `npm ci --prefix frontend`. Frontend lint and formatting reuse backend tooling. Run from repository root:

```powershell
npm run typecheck --prefix backend
npm run lint --prefix backend
npm run format:check --prefix backend
npm run build --prefix backend
npm run typecheck --prefix frontend
npm run lint --prefix frontend
npm run format:check --prefix frontend
npm run build --prefix frontend
```

## PostgreSQL and browser regression tests

Create a new disposable local database ending in `_test`. These tests delete application records. Never point them at development or shared data. Migrate as its owner using `NODE_ENV=test` and `TEST_DATABASE_URL`. After migration, grant a restricted runtime role CRUD on the application tables using the deployment guide; it needs no access to `_prisma_migrations`. Migration status and schema comparison run with the owner URL.

```powershell
# Set TEST_DATABASE_URL privately to the disposable database owner's URL first.
$env:NODE_ENV = 'test'
npm run db:generate --prefix backend
npm run db:migrate --prefix backend
cd backend
npx --no-install prisma migrate status
npx --no-install prisma migrate diff --from-config-datasource --to-schema prisma/schema.prisma --exit-code
cd ..
# Change TEST_DATABASE_URL privately to the restricted QA runtime URL.
npm run build --prefix backend
npm test --prefix backend
npm run test:runner --prefix backend
$env:PLAYWRIGHT_CHANNEL = 'msedge'
node scripts/verify-browser.mjs
```

For Chromium, omit `PLAYWRIGHT_CHANNEL` and run `npx playwright install chromium` in `frontend` first. The runner starts its own API/UI on 3003/5176, verifies the API child's identity, and shuts down its servers. Development ports 3002/5175 are left alone. Remove test environment variables afterward. Windows sandbox process restrictions can cause `spawn EPERM`; run in a terminal allowed to launch Node/Edge processes.

## Dependency security

Run all four commands, even when one reports a vulnerability:

```powershell
npm audit --include=dev --prefix backend
npm audit --omit=dev --prefix backend
npm audit --include=dev --prefix frontend
npm audit --omit=dev --prefix frontend
```

Both full and production gates remain blocking in CI. Explicit step conditions let later audits execute after an earlier failure. `--omit=dev` can still include Prisma's optional peer dependency chain; do not assume an advisory affects development only. See the security evidence for resolved versions and dependency paths.

## Docker and CI

On a Docker-enabled host, follow [deployment.md](deployment.md), then run `docker compose config --quiet`, `docker compose up --build -d --wait --wait-timeout 180` and `node scripts/verify-compose.mjs`. Finish with `docker compose down`. Use a separate Compose project and disposable credentials/volume for QA; never delete a development volume.

The GitHub workflow repeats installation, migration, quality, API, browser and security checks, plus a separate fresh-stack container smoke job. Docker is unavailable on this workstation. New container and hosted CI results require publication approval; earlier successful container jobs are baseline evidence only.
