# Requirements and scope

Task 2: Private task tracking with account registration, task CRUD, priorities, status, UTC deadlines, search, filters, pagination, and account summaries.

The owner explicitly requested this project and a separate repository. The implementation uses React, TypeScript/Express, PostgreSQL and Prisma. Core checks cover independent accounts, owner-enforced CRUD, status/priority/deadline, search/filter/pagination, summaries, stale edits and cross-account denial.

Shared engineering deliverables include validation, safe errors, audit events, relational migrations, API documentation, tests, Docker configuration and CI. Stronger session and concurrency protections are implementation decisions; they are not presented as verbatim official criteria.
