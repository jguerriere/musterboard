# Roadmap

Musterboard is built in milestones. Each maps to requirement IDs in the [PRD](docs/prd.md).

## Milestone 0: Foundations (now)
- Monorepo skeleton (pnpm workspaces): `apps/web`, `apps/api`, `packages/domain`, `packages/db`, `packages/mcp`
- CI on GitHub Actions: lint, type check, unit tests
- Docker Compose for local development (API, worker, PostgreSQL)
- Database schema and migrations for the core entities
- OpenAPI spec generation from route schemas
- Seed script that loads [sample-data/](sample-data/)

## Milestone 1: Curriculum and scheduling
- Courses, versions and sessions (CUR-01 to CUR-03, CUR-06)
- Prerequisite rule engine with unit tests (CUR-04)
- Offerings and meetings, calendar views (SCH-01 to SCH-03, SCH-07)
- Sign-in with Microsoft, Google and email (IDN-01 to IDN-05)

## Milestone 2: Instructors and staffing
- Availability windows (INS-01), qualifications (INS-04), staffing suggestions (INS-02, INS-03)
- Pay credit export (INS-07), iCal feed (INS-06)

## Milestone 3: Enrollment, attendance and certificates
- Registration, approvals, waitlists (REG-01 to REG-07)
- Mobile-first, offline attendance (ATT-01 to ATT-05, MOB-05, MOB-06)
- PDF certificates and verification page (CER-01 to CER-04)

## Milestone 4: Portals, reports, agents and migration
- Student, instructor and department portals (POR-01 to POR-03)
- Standard reports and exports (RPT-01, RPT-02)
- MCP server (API-03, API-04)
- Migration toolkit and reconciliation report

## Starter issues (good first issue)

These are well-bounded and need little context:

1. **Add a Docker Compose file** with PostgreSQL 16 and a placeholder API service.
2. **Write the sample-data loader**: read the CSV files in `sample-data/` and print counts per file.
3. **Prerequisite rule evaluator (pure function)**: given rules in AND/OR groups and a person's completions, return pass, fail and reasons. Spec in CUR-04.
4. **Shift derivation helper**: map a start time to AM, PM or Night from configurable ranges (SCH-03), with tests.
5. **Certificate verification page mockup**: a static, accessible HTML page showing name, certification, dates and status only (CER-03, MOB-09).
6. **Attendance screen wireframe**: a phone-first mockup following MOB-05 (Figma, Penpot or HTML).
7. **Generate more fake data**: a script that generates realistic fake people, departments and classes at configurable scale.
8. **Glossary**: a `docs/glossary.md` explaining fire-service training terms (offering, session, designation, reciprocity) for developers new to the domain.
9. **Docs review**: read the PRD and open an issue for any requirement without clear acceptance criteria.
10. **Choose the query layer**: a short comparison of Drizzle and Prisma for this schema, as a draft ADR.
