# Workspace Database — Schema

Database: `cocarr_workspace` (MySQL). Owner service:
[`cocarr-workspace-api`](https://github.com/CoCarr-org/cocarr-workspace-api).

The authoritative schema is the owner service's Sequelize models
(`src/models/`), applied via `db.sync({ alter: true })` on boot. This document
is the human-readable reference.

## Tables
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

## Conventions
- Primary keys are UUID strings (`DataTypes.STRING` + `uuidv4()` default).
- Timestamps: Sequelize `createdAt` / `updatedAt`.
- Soft lifecycle via explicit columns (`revokedAt`, `expiresAt`, `status`),
  not global paranoid deletes.

## Migrations
For changes `db.sync` handles poorly (index rename, column type change on a large
table), add a numbered SQL file under `migrations/` and apply it as a release
step. See the note in `cocarr-core-api/CLAUDE.md` about a unique-index change that
`db.sync({alter:true})` cannot perform safely.
