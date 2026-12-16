# Musterboard

**Open-source training scheduling and records for fire and public-safety academies.**

Musterboard is a planned web application for the people who run training academies for fire departments, EMS, rescue squads and other public-safety agencies. It covers what an academy office does every day: building the course catalog, scheduling classes, staffing them with qualified instructors, enrolling students, taking attendance, issuing certificates, and keeping a permanent training record for every member.

> **Status: design phase.** There is no running code yet. The product requirements, domain model and architecture are written, and the first milestones are ready to pick up. This is the best time to get involved: the decisions made now shape everything after.

## Why this exists

Many academies run on aging, single-purpose systems built for one organization years ago. The same problems come up again and again:

- No online registration. Enrollment happens by phone, email and paper, and students never know whether they are registered.
- No self-service. Students, instructors and department training officers cannot see their own schedules, transcripts or certificates.
- Paper attendance typed in later, so records are hard to trust.
- Certificates printed by hand from report templates.
- Business rules (prerequisites, approvals, pay rates) buried in free-text notes instead of enforced by the system.
- Desktop-only screens, plain-HTTP security, no API, and data that is hard to get out.

Commercial products exist, but they are often expensive for volunteer-heavy and county-run academies, and they rarely fit how academies actually work: courses built from reusable sessions, instructors qualified per session and role, firehouse classes hosted by departments, and certifications from several issuing bodies. Musterboard aims to be a free, modern, well-documented option that any academy can run or adapt.

## Built with

TypeScript end to end, PostgreSQL, an API-first backend with an OpenAPI spec, a React installable web app (PWA), and an MCP server for AI agents. Runs on Railway by default or anywhere with Docker; see the [deployment and cost guide](docs/deployment.md). The reasoning is in [ADR 0001](docs/adr/0001-architecture-and-headless-strategy.md).

## What it will do

| Area | Highlights |
|---|---|
| Curriculum | Courses with versions, reusable sessions, structured prerequisite rules (AND/OR, maximum age, exemptions) |
| Scheduling | Course offerings (cohorts), meetings with real times, calendar views, firehouse class requests, bulk copy |
| Instructors | Availability windows, qualifications by session and role, staffing suggestions, pay-credit export |
| Registration | Online enrollment with department approval, waitlists, prerequisite checks, duplicate detection |
| Attendance | Mobile-first rosters that work offline, scores and pass/fail, completion rules, make-ups |
| Certificates | PDF certificates from editable templates, QR verification page, reciprocity requests |
| Portals | Self-service for students, instructors and department training officers |
| Reporting | Exports on every list, standard reports, leadership dashboard |
| Sign-in and integrations | Microsoft and Google sign-in or email and password; email through Microsoft 365, Google Workspace or SMTP; optional calendar sync |
| Agents and API | API-first design with an OpenAPI spec, plus an MCP server so AI agents can work with the system safely |

See the full [product requirements](docs/prd.md).

## Documentation

| Document | What's in it |
|---|---|
| [Product requirements](docs/prd.md) | Goals, roles, domain model, functional requirements with IDs and acceptance criteria, workflows, non-functional requirements, release plan |
| [UX principles and mobile strategy](docs/ux-and-mobile.md) | Common LMS pain points and how Musterboard avoids them; mobile-first screens and requirements |
| [Domain model](docs/domain-model.md) | Entity relationship diagram and how a typical legacy academy system maps to the new model |
| [Open questions](docs/open-questions.md) | Questions every adopting academy should answer, with the working assumptions the PRD builds to |
| [Deployment and cost guide](docs/deployment.md) | Where to run it, who should own it, and a monthly budget |
| [Migration guide](docs/migration.md) | How to move history out of a legacy system |
| [Architecture (ADR 0001)](docs/adr/0001-architecture-and-headless-strategy.md) | Language, stack, UX layer and the API-first, agent-ready strategy |
| [Roadmap](ROADMAP.md) | Milestones and starter issues |

## Get involved

We want help from developers, designers, and especially people who work in or around training academies: training officers, instructors, academy office staff, and anyone who has fought with a training records system.

- **Share how your academy works.** Answer the [open questions](docs/open-questions.md) for your organization in a Discussion. Real workflows are the most valuable input right now.
- **Build the foundation.** The stack is chosen ([ADR 0001](docs/adr/0001-architecture-and-headless-strategy.md)); the first milestone is the project skeleton, schema and API.
- **Pick up a starter issue.** Look for the `good first issue` label, or see the list in the [roadmap](ROADMAP.md).
- **Read [CONTRIBUTING.md](CONTRIBUTING.md)** before opening a pull request.

Everyone taking part agrees to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## A note on data

Never post real student, instructor or department data in issues, pull requests, screenshots or sample files. Use the made-up records in [sample-data/](sample-data/) or generate your own fake data. Training records include personal information about real people, sometimes minors.

## License

Musterboard is licensed under the [Apache License 2.0](LICENSE).
