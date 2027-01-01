# Restaurant ERP — Backend API

A multi-domain restaurant management API with client ordering, operational workflows, authentication, PostgreSQL persistence and internal event handling.

**Stack:** NestJS · TypeScript · Prisma · PostgreSQL · Docker · Swagger/OpenAPI · GitHub Actions

![CI](https://img.shields.io/github/actions/workflow/status/YasserKhiat/erp-backend/ci.yml?branch=develop&label=Build%20%26%20Quality)

## System architecture

```mermaid
flowchart LR
    C[Customer portal] --> API[NestJS REST API]
    S[Staff dashboard] --> API
    API --> AUTH[JWT and role guards]
    API --> D[Domain services]
    D --> DB[(PostgreSQL / Prisma)]
    D --> E[Internal events]
    E --> N[Notifications and follow-up workflows]
```

| Component | Repository | Role |
| --- | --- | --- |
| API | [erp-backend](https://github.com/YasserKhiat/erp-backend) | Business rules, persistence and authentication |
| Customer portal | [erp-front-end-client](https://github.com/YasserKhiat/erp-front-end-client) | Customer ordering and reservations |
| Staff dashboard | [erp-frontend-backoffice](https://github.com/YasserKhiat/erp-frontend-backoffice) | Restaurant operations and management |
| Alternate staff UI | [erp-front-end](https://github.com/YasserKhiat/erp-front-end) | Separate back-office implementation |

## Business domains

| Domain | Capabilities |
| --- | --- |
| Ordering and payments | Cart/order lifecycle, payment workflows and sales |
| Restaurant operations | Reservations, tables, menu and stock management |
| Management | Finance, analytics, procurement and reporting |
| Customer experience | Reviews, loyalty and notifications |
| Platform | JWT/role guards, DTO validation, audit and API contracts |

The application is organized as a **modular monolith**, not a collection of microservices. Internal domain events decouple follow-up workflows such as notifications and stock/loyalty updates.

## Run and explore

```bash
git clone --branch develop https://github.com/YasserKhiat/erp-backend.git
cd erp-backend
cp .env.example .env
# Configure PostgreSQL, a unique JWT secret and required integration settings.
docker compose up --build -d
docker compose run --rm api npm run prisma:deploy
```

The current Compose file starts the API only. Use an authorized PostgreSQL database (local or your own RDS instance), never a shared production database for development.

- API health: http://localhost:3000/health
- OpenAPI/Swagger: http://localhost:3000/docs
- [Detailed setup, environment variables and integrations](docs/operations.md)
- [Frontend integration contract](FRONTEND_HANDOFF.md)

## Engineering evidence

- [Domain implementation](src) and [Prisma schema/migrations](prisma).
- [Build and quality workflow](.github/workflows/ci.yml), [security workflow](.github/workflows/security.yml), and [CodeQL](.github/workflows/codeql.yml).
- [End-to-end tests](test) and [smoke scripts](scripts).

```bash
npm ci
npm run prisma:generate
npm run test:validation
npm run test:e2e
```

An appropriate test database and environment are needed; do not run migrations or tests against a live database.

## Status and next steps

This is a team portfolio project with an extensive codebase and validation scripts. CI badges report the live workflow status; they are not a claim of production readiness. Priorities include reproducible local database setup, coverage of critical domain transitions, dependency review and deployment verification.
