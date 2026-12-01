# Security and verification evidence — December 1, 2026

Task 2, based on `77af78b84b3658aa6ce5b130fbbd553022706f10`. The prepared candidate adds targeted dependency fixes, CI audit scheduling, documentation and screenshots. No frontend application source, styles, API behavior or database migrations were changed. This directory records local candidate verification; it does not claim a new GitHub run before publication.

## Exact CI failure

The [failed workflow](https://github.com/Alliance2k2/arrowstack-task-management-system/actions/runs/46648852258) passed backend/API tests, frontend checks/build, browser scenarios and the separate container job. Its Full backend dependency audit returned exit 1 for four affected packages: one critical and three high entries caused by two advisories. The remaining audits were skipped by the workflow's default success condition. See the [exact audit excerpt](failed-ci-audit.txt) and [job/step metadata](baseline-ci-jobs.json).

| Package | Before → after | Severity | Advisory |
| --- | --- | --- | --- |
| cross-spawn | 7.0.6 → 7.1.0 | Critical | [Windows batch command injection](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) |
| effect | 3.20.0 → 3.22.1 | High | [TemplateLiteral regex denial of service](https://github.com/advisories/GHSA-7589-6fvf-x4pw) |
| @prisma/config | 7.10.1, unchanged | High via effect | Patched through its scoped effect override |
| prisma | 7.10.1, unchanged | High via @prisma/config | Patched transitive dependency; no major downgrade |

Dependency chains observed before and after:

- `argon2@0.45.2 → cross-env@10.1.0 → cross-spawn`; `eslint@10.14.0 → cross-spawn`.
- `prisma@7.10.1 → @prisma/dev@0.24.17 → foreground-child@3.3.1 → cross-spawn`.
- `prisma@7.10.1 → @prisma/config@7.10.1 → effect`. Prisma also appears as an optional peer of `@prisma/client`.

The backend package.json pins cross-spawn 7.1.0 globally and effect 3.22.1 specifically under @prisma/config. All cross-spawn parent ranges accept this 7.x update; Effect remains on 3.x. Prisma generation, migrations, builds and regressions exercise the scoped override. Only these two resolved package records and their registry integrities changed in each backend lockfile. Existing minimatch overrides are retained. No audit force operation, ignore list, severity threshold or nonblocking security step was introduced. Reassess the scoped override when Prisma ships a compatible patched dependency declaration. See the [installed dependency graph](dependency-tree.json).

## Fresh registry audits

| Target | Before findings | After findings | Raw JSON |
| --- | --- | --- | --- |
| backend / full | 4 | 0 | [before](audit-backend-full-before.json) / [after](audit-backend-full-after.json) |
| backend / production | 4 | 0 | [before](audit-backend-production-before.json) / [after](audit-backend-production-after.json) |
| frontend / full | 0 | 0 | [before](audit-frontend-full-before.json) / [after](audit-frontend-full-after.json) |
| frontend / production | 0 | 0 | [before](audit-frontend-production-before.json) / [after](audit-frontend-production-after.json) |

Full audits explicitly include development dependencies. Production-only audits still reported both advisory chains before the fixes; the optional peer/install graph must not be labeled development-only. Counts are npm's observed advisory results on December 1, not a guarantee of the absence of all vulnerabilities. Earlier zero counts in the archive are dated observations, not current certifications.

All four CI audit steps remain blocking. Explicit status conditions now run each audit after its corresponding successful install even if an earlier check fails; no failure is suppressed.

## Local verification

Windows; Node 24.20.0; npm 11.19.0; PostgreSQL 18.6; Playwright/Edge. Clean npm ci passed for both applications. 2 migration(s) applied to new `tasks_release_20261201_test` on the separate loopback QA cluster at port 55441; status was current and schema comparison reported no difference. API/browser tests used audit_runtime with CRUD grants, no superuser/role/database creation, and no migration-table grant. The QA cluster uses loopback trust only for disposable tests and is stopped after verification. Development databases at port 55439 and private environment files were preserved.

- Backend: 36 API/configuration/concurrency tests passed; TypeScript, lint, formatting and build passed.
- Frontend: TypeScript, lint, formatting and production build passed.
- Runner ownership safety regression: 1 passed.
- Browser: 6 scenarios passed, including workflow, outage/recovery, expiry and responsive checks. The existing suite refreshed desktop and mobile task screenshots.

Evidence: [command transcript](verification.txt), [exit-code results](verification-results.json). PowerShell informational stderr is displayed with NativeCommandError wrappers in the transcript; success is determined by the recorded native exit code, not stderr text. An initial harness attempt stopped on successful Prisma informational stderr; correcting that harness behavior did not change project code.

The first browser attempt ran concurrently with Task 1 and timed out at 30 seconds in the full task workflow after CRUD, near sign-out; five other scenarios passed. The trace showed completed actions rather than a failing application assertion. The complete six-scenario suite then passed alone with unchanged tests and timeout (first workflow 22.8 seconds). Both attempts are retained: [initial results](verification-results-initial.json), the command transcript above, and [solo rerun](browser-rerun.txt). This suggests timing sensitivity on this workstation; it does not prove the cause or justify weakening assertions. Generated traces remain ignored because they contain session details.

Backend formatting was normalized locally. Explicit LF checkout rules prevent Windows line-ending differences from tripping the existing formatter. Desktop/mobile screenshots were visually inspected; layouts and colors were preserved.

## Hosted and container gate

Docker is not installed on this workstation. The baseline December 1 container job passed, as recorded above, but the candidate's changed dependencies require a new hosted image build, migration and functional smoke run. No new container or GitHub Actions success is claimed. Publication and new hosted verification are awaiting explicit owner approval. The updated workflow retains both the verify and containers jobs.
