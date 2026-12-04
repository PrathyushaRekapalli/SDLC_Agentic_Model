# Agentic Software Engineering Platform

This workspace contains a Spring Boot engineering backend and a Next.js frontend
for the URL Shortener assessment prototype.

## Local startup

Docker is recommended for the complete stack:

```powershell
Copy-Item .env.example .env
# Replace placeholder passwords and tokens before use.
docker compose up --build
```

Services:

- Frontend: `http://127.0.0.1:3000`
- Backend: `http://127.0.0.1:8080`
- Health: `http://127.0.0.1:8080/actuator/health`
- PostgreSQL: `127.0.0.1:5432`

The Docker setup was generated but was not validated by this host because Docker
was unavailable during implementation.

## Run without Docker

Backend:

```powershell
cd backend
$env:JAVA_HOME = '<path-to-jdk-21>'
$env:PLATFORM_DATABASE_URL = 'jdbc:postgresql://localhost:5432/agentic_platform_db'
$env:PLATFORM_DATABASE_USERNAME = '<database-user>'
$env:PLATFORM_DATABASE_PASSWORD = '<database-password>'
$env:PLATFORM_API_TOKEN = '<random-32-character-token>'
.\mvnw.cmd spring-boot:run
```

Frontend:

```powershell
cd frontend
Copy-Item .env.local.example .env.local
npm install
npm run dev
```

## Validation

```powershell
cd backend
.\mvnw.cmd test

cd ..\frontend
npm run lint
npm run build
```

The backend test suite currently uses H2. PostgreSQL compatibility and Docker
startup require separate validation in an environment with PostgreSQL/Docker.
