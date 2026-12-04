# Agentic Engineering Platform Frontend

This Next.js TypeScript application provides the engineering workspace and URL
Shortener navigation shell.

## Run

```powershell
npm install
Copy-Item .env.local.example .env.local
npm run dev
```

Open `http://localhost:3000`. Set `NEXT_PUBLIC_API_BASE_URL` to the Spring Boot
backend URL and optionally set `NEXT_PUBLIC_OPERATOR_TOKEN` for a local browser
session. A static browser-held token is suitable only for trusted local use.
Production authentication should use server-managed sessions or a secure proxy.

## Validation

```powershell
npm run lint
npm run build
```

## Current scope

- Next.js App Router and TypeScript
- Tailwind CSS
- TanStack Query provider
- Engineering and URL Shortener route shells
- API environment and bearer-token helper

Live project, requirement, workflow, approval, and URL management cards are
connected to the existing Spring Boot APIs.

On the Workflows page, enter a requirement ID and select **Start workflow**.
If no task plan exists, the page analyzes the requirement and local project
repository and creates the architecture analysis and task plan before starting.
An existing plan is not recreated. Ambiguous requirements must be clarified
before a plan can be created; repository analysis requires a readable local
directory, not a remote Git URL. The resulting workflow ID is shown on the page.
