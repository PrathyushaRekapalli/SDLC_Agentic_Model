# Architecture

The implementation uses a Spring Boot 4 backend and Next.js 16 frontend.

## Backend flow

`Requirement -> analysis -> clarification -> repository analysis -> architecture -> DAG -> workflow -> worktree -> coding/testing/security/review -> approval -> report`

## Modules

- Project and requirement management
- Deterministic requirement, repository, architecture analysis
- DAG task planning and persisted workflow state
- Human approval and bounded recovery
- Git worktree execution
- URL Shortener
- Metrics and engineering reports

## Persistence

Flyway migrations V1 through V17 create the engineering and URL Shortener
schemas. Tests use H2; PostgreSQL validation remains required for production
readiness.
