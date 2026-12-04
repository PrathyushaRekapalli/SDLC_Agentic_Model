# Engineering platform backend

The backend provides project, requirement, repository analysis, architecture,
task planning, workflow, approval, recovery, worktree, coding, testing, quality,
reporting, documentation, and URL Shortener modules. All APIs are protected by
a single-operator access token except the public health endpoint and public URL
redirects. Multi-user authentication and production deployment are not
implemented.

## Requirements

- JDK 21, with `JAVA_HOME` pointing to the JDK.
- Internet access on the first run, so the Maven wrapper can download Maven and
  project dependencies.
- A dedicated PostgreSQL database for the engineering platform. The configured
  database user needs permission to create tables and manage Flyway migrations.

## Run

From this directory in PowerShell:

```powershell
$env:PLATFORM_DATABASE_URL = 'jdbc:postgresql://localhost:5432/agentic_platform_db'
$env:PLATFORM_DATABASE_USERNAME = '<database-user>'
$env:PLATFORM_DATABASE_PASSWORD = '<database-password>'
$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
try { $rng.GetBytes($bytes) } finally { $rng.Dispose() }
$env:PLATFORM_API_TOKEN = [Convert]::ToBase64String($bytes).TrimEnd('=').Replace('+','-').Replace('/','_')
.\mvnw.cmd spring-boot:run
```

Check `http://localhost:8080/actuator/health`; a healthy service returns an
`UP` status. It includes a database connectivity check. Flyway creates the
project and requirement tables, and Hibernate validates their mappings at startup.
The URL Shortener's separate database will be configured with that module.
Use environment variables or another secret manager; do not commit credentials.

## Project API

The service binds to `127.0.0.1` by default. All endpoints except
`/actuator/health` require `Authorization: Bearer <PLATFORM_API_TOKEN>`. The
token must contain 32-256 URL-safe characters. Generate a new random token as
shown above, and do not put it in source control or repository URLs.

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/projects` | Register project metadata |
| GET | `/api/projects?page=0&size=20` | List projects (maximum size 100) |
| GET | `/api/projects/{id}` | Retrieve a project |
| POST | `/api/projects/{id}/analyze` | Scan a registered local repository read-only |
| GET | `/api/projects/{id}/repository-analysis` | Retrieve the latest repository analysis |

Example request body:

```json
{"name":"Demo","repositoryLocation":"D:\\work\\demo","defaultBranch":"main"}
```

Registration only stores metadata; it does not inspect, clone, or execute the
repository. Do not include passwords or tokens in `repositoryLocation`.

The static bearer token identifies one operator; it does not provide separate
users, project-level permissions, token expiry, or audit-grade attribution.
It is for a trusted local prototype only. Never expose this HTTP service to a
network without TLS and an appropriate authentication and authorization design.

## Requirement API

These endpoints use the same bearer token:

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/requirements` | Submit a requirement for an existing project |
| GET | `/api/requirements/{id}` | View its original text and status |
| GET | `/api/requirements/{id}/versions?page=0&size=20` | View version history |
| POST | `/api/requirements/{id}/versions` | Add a full revised version |
| GET | `/api/requirements/{id}/versions/{number}` | View one version |
| POST | `/api/requirements/{id}/analyze` | Analyze the latest immutable requirement version |
| GET | `/api/requirements/{id}/analysis` | Retrieve latest normalized analysis |
| POST | `/api/requirements/{id}/clarify` | Record answers, create a revised version, and reanalyze |
| POST | `/api/requirements/{id}/plan` | Generate and persist a dependency-aware task plan |
| GET | `/api/requirements/{id}/plan` | Retrieve the latest task plan |
| GET | `/api/requirements/{id}/plan/ready` | List tasks whose dependencies are complete |

## Workflow API

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/workflows` | Start or return an active workflow |
| GET | `/api/workflows/{id}` | Retrieve workflow status |
| POST | `/api/workflows/{id}/stop` | Safe-stop a running workflow |
| POST | `/api/workflows/{id}/resume` | Resume a stopped workflow |
| POST | `/api/workflows/{id}/tasks/complete` | Mark a task complete |
| GET | `/api/workflows/{id}/events` | Read the workflow audit timeline |

## Approval API

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/workflows/{workflowId}/approvals` | Request approval |
| GET | `/api/workflows/{workflowId}/approvals` | List workflow approvals |
| GET | `/api/approvals` | List pending approvals |
| POST | `/api/approvals/{id}/approve` | Approve an action |
| POST | `/api/approvals/{id}/reject` | Reject and move to controlled rework |

## Failure recovery API

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/workflows/{workflowId}/failures` | Record and classify a task failure |
| POST | `/api/failures/{failureId}/retry` | Dispatch an eligible bounded retry |
| GET | `/api/workflows/{workflowId}/failures` | Read workflow failure history |

## Dynamic replanning API

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/workflows/{workflowId}/replan` | Create a new requirement version and revised DAG |
| GET | `/api/workflows/{workflowId}/replans` | Read replanning history |

## Agent provider API

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/agent/provider` | Report whether the configured provider has credentials |

## Isolated execution API

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/workflows/{workflowId}/worktrees` | Create a feature worktree |
| GET | `/api/workflows/{workflowId}/worktrees` | List workflow worktrees |
| GET | `/api/worktrees/{worktreeId}/status` | Read changed files and diff summary |
| POST | `/api/worktrees/{worktreeId}/discard` | Remove and discard an active worktree |

## Coding agent API

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/worktrees/{worktreeId}/coding/files` | Create or update one explicit UTF-8 text file |
| GET | `/api/workflows/{workflowId}/artifacts` | List recorded coding artifacts |

## Testing agent API

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/worktrees/{worktreeId}/tests` | Execute an allowlisted test/build command |
| GET | `/api/workflows/{workflowId}/test-results` | Read persisted test evidence |

## Security and review API

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/workflows/{workflowId}/worktrees/{worktreeId}/review` | Run deterministic security and acceptance review |
| GET | `/api/workflows/{workflowId}/security-findings` | List security findings |
| GET | `/api/workflows/{workflowId}/review-reports` | List review recommendations |

## Metrics and reporting API

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/workflows/{workflowId}/metrics` | Calculate persisted workflow metrics |
| GET | `/api/workflows/{workflowId}/report` | Generate a final engineering report |
| GET | `/api/metrics` | Global metrics guidance |

## Documentation agent API

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/workflows/{workflowId}/worktrees/{worktreeId}/documentation` | Generate `docs/engineering-summary.md` |
| POST | `/api/requirements/{id}/architecture` | Produce architecture and impact analysis |
| GET | `/api/requirements/{id}/architecture` | Retrieve the latest architecture analysis |

Example request body:

```json
{"projectId":"00000000-0000-0000-0000-000000000000","originalText":"Build a URL shortener"}
```

Replace the example ID with an existing project ID. The original text is
preserved exactly, and version 1 is created in the same transaction. Status
`SUBMITTED` means the text was stored; it does not mean AI analysis occurred.

To revise, submit the entire updated text and a reason:

```json
{"expectedVersion":1,"inputText":"Build a URL shortener with analytics","changeReason":"Clarify analytics"}
```

`expectedVersion` must match the latest version; otherwise the API returns
409 and the client should reload history. Revisions preserve the original
submission. They do not yet trigger analysis, clarification, or replanning.

## Test

```powershell
.\mvnw.cmd test
```

Tests use a separate in-memory H2 database and run the actual Flyway migration.
They do not establish PostgreSQL compatibility; validate against a dedicated
PostgreSQL instance before deployment.

## Implementation status

Implemented and covered by focused tests:

- Project and requirement CRUD/version/clarification flows
- Deterministic requirement, repository, and architecture analysis
- Persisted task DAG generation and ready-task selection
- Workflow state, events, stop/resume, and task completion
- Human approval request/approve/reject
- Bounded failure classification and retry state
- Dynamic requirement replanning
- URL Shortener create/list/update/deactivate/redirect/analytics
- OpenAI-compatible provider interface
- Git worktree create/status/discard
- Constrained coding and allowlisted test execution
- Deterministic security/review findings and reports
- Metrics and engineering report generation
- Documentation summary artifact generation
- Next.js engineering and URL workspaces

Not yet production-ready or not yet implemented:

- Live external model use in the requirement agent
- Real coding agent generation beyond constrained file writes
- Docker/Kubernetes sandbox execution
- PostgreSQL and Docker startup validation
- Multi-user authentication and project authorization
- SSE/WebSocket progress streaming
- A complete UI for every backend module
- Production merge/deployment automation
