# cocarr-workspace-db

> Workspace Database

Part of the **Cocarr Enterprise Platform** ([CoCarr-org](https://github.com/CoCarr-org)).

Topics: `mysql`, `database`, `sequelize`

## Purpose
Schema documentation, hand-written SQL **migrations** and **seed** data for the
**Workspace Database** (`cocarr_workspace`).

> **Important:** the schema is *owned by the service*, not this repo. The service
> ([`cocarr-workspace-api`](https://github.com/CoCarr-org/cocarr-workspace-api)) defines the tables as
> **Sequelize** models and creates/updates them at boot via
> `db.sync({ alter: true })`. This repo exists to **document** that schema, hold
> **production-grade SQL migrations** (where `db.sync` is too blunt), and provide
> **seed** data. It is not a Prisma project — the platform uses Sequelize + MySQL
> (see [`cocarr-docs` ADR-0001](https://github.com/CoCarr-org/cocarr-docs/blob/develop/adr/0001-reuse-not-rewrite.md)).

## Contents
```
docs/SCHEMA.md   # the tables in this database and who owns them
migrations/      # ordered, hand-written SQL for production-grade changes
seeds/           # seed data (SQL or scripts)
```

## Tables
See [`docs/SCHEMA.md`](docs/SCHEMA.md).

| Table(s) | Purpose |
|---|---|
| `employees` | Employee records; EMP-000001 code, firebaseUid stored separately. |
| `departments` | Org units; nestable via parentDepartmentId. |
| `designations` | Job titles with a seniority level. |
| `teams` | Teams within departments. |
| `employeeDocuments` | Onboarding paperwork (fileKey via image proxy). |
| `candidates` | Recruitment pipeline; converts to an employee on hire. |
| `accessRequests` | Additional-access workflow records. |
| `counters` | Monotonic counters (employee-code allocation). |

## Local database
Use the dev stack in [`cocarr-devops`](https://github.com/CoCarr-org/cocarr-devops)
(`docker/docker-compose.dev.yml`) for a local MySQL, then point the owning
service's `DB_*` at it and let it sync the schema.

## License
[MIT](LICENSE).
