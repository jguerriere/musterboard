# Deployment and cost guide

Musterboard is designed to run on **one infrastructure provider**. The recommended default is [Railway](https://railway.com), which hosts the app, the background worker, the PostgreSQL database, file storage and backups in one project with one bill. A self-hosted Docker Compose setup is the alternative for academies that must run on their own servers.

> Prices below were checked in December 2026 and are estimates. Check the provider's current pricing before you budget.

## Who should own it

- **The academy (or its sponsoring government) owns the hosting account**, not an individual volunteer or vendor. Use an organization email and at least two administrators.
- Day-to-day operation can be done by the academy's IT staff, a contracted developer, or a managed-hosting partner. Upgrades are a redeploy of a new release.
- Keep production and a separate staging environment in the same project, so changes are tried before they reach real records.

## Recommended setup on Railway

One Railway project with these services:

| Service | What it runs | Notes |
|---|---|---|
| `web` | React PWA (static files) | Can be served by the API service to save a service |
| `api` | HTTP API, OpenAPI spec, MCP server endpoint | Scale up first if pages slow down |
| `worker` | Background jobs: email, waitlists, reminders, PDF certificates, exports | Same image as `api`, different start command |
| `postgres` | PostgreSQL database | Use Railway's Postgres with a volume and scheduled backups |
| `storage` | Certificate PDFs, uploaded evidence files | Railway bucket or volume |

Use the Railway **Pro** plan for production: it supports team members, more resources and backups. Hobby is fine for a demo or pilot.

### Email and text messages

Railway does not send email or SMS. Musterboard keeps these behind **swappable adapters**, so an academy can use whatever its organization already has:

- **Email:** Microsoft 365, Google Workspace or Gmail, any SMTP server, or an API provider such as Resend, Postmark or Amazon SES.
- **SMS (later phase):** Twilio or a similar provider.

These are the only parts that may need a second account, and they are optional at launch if the academy uses its existing mail server over SMTP.

## Monthly cost estimate

Railway charges a monthly subscription that counts toward usage ($5 Hobby, $20 Pro), then bills actual use: about **$20 per vCPU-month** and **$10 per GB of memory per month**, metered by the minute, plus storage and outbound traffic.

| Academy size | Typical load | Hosting estimate (Railway) |
|---|---|---|
| Pilot / small academy | Under 5,000 people, a few hundred classes a year | **$20 to $35 / month** (mostly covered by the Pro minimum) |
| Medium academy | 10,000 to 50,000 people, 2,000 to 5,000 classes a year, about 150 instructors | **$40 to $75 / month** |
| Large or multi-academy | 100,000+ people, heavy reporting, several environments | **$75 to $150 / month** |

What drives the cost: the database's memory (the largest line), the API's memory, PDF rendering bursts, and a staging environment (roughly 30 to 50% extra if left running; it can sleep when unused).

**Budget line for an academy:** plan for **$30 to $100 a month for hosting**, plus:

| Item | Typical cost |
|---|---|
| Email sending (if not using existing SMTP) | $0 to $20 / month |
| SMS (later phase, optional) | Pay per message, roughly $0.01 per text plus carrier fees |
| Domain name | About $15 / year |
| Support or maintenance contract (optional) | Varies; the main real cost for most academies |

## Other places to run it

Musterboard is not tied to Railway. The same container images run on Azure, Google Cloud, AWS or any container host, which suits academies whose organization already has an agreement with one of those clouds. Use a managed PostgreSQL service there and S3-compatible storage.

## Self-hosted alternative

The repository will ship a `docker-compose.yml` that runs the same services (API, worker, PostgreSQL, file storage) on any Linux server or virtual machine the academy already has. This suits academies that must keep data in their own data center. The academy then owns patching, backups and monitoring. A 2 vCPU, 4 GB server is enough for a medium academy.

## Backups and recovery

- Daily database backups kept for at least 30 days, plus point-in-time recovery where the plan supports it.
- A monthly test restore into staging.
- A full CSV export of all data available to administrators at any time (see API-05 in the [PRD](prd.md)).

## Sources

- Railway pricing documentation: https://docs.railway.com/pricing/plans
- Railway billing explained: https://docs.railway.com/pricing/understanding-your-bill
