# Setup

## Backend

Use JDK 21 and a PostgreSQL database. Set `PLATFORM_DATABASE_URL`,
`PLATFORM_DATABASE_USERNAME`, `PLATFORM_DATABASE_PASSWORD`, and
`PLATFORM_API_TOKEN`. Run `backend/mvnw.cmd spring-boot:run`.

## Frontend

Copy `frontend/.env.local.example` to `frontend/.env.local`, then set the API
base URL and optional local operator token. Run `npm run dev`.

## Docker

Docker Compose files are provided. Docker startup is not validated on this host.
