# LeadBridge

LeadBridge is a lead capture and business automation platform. This repository
contains the frontend, backend, Supabase database assets, API tooling, and
project documentation.

## Technology stack

- **Frontend:** React, Vite, TypeScript, Tailwind CSS, React Router, Lucide React,
  Supabase JavaScript client, and Zod
- **Backend:** Node.js, Express, TypeScript, Supabase JavaScript client, Zod,
  Resend, Google Sheets API, and Slack Incoming Webhooks
- **Database:** Hosted Supabase PostgreSQL with versioned SQL migrations and RLS
- **Development and testing:** Git, GitHub, Postman, Vitest, and Supertest

## Project structure

```text
frontend/   React + Vite application
backend/    Express API application
supabase/   SQL migrations, seed outline, and database notes
postman/    API collection and local environment
docs/       Architecture, API, database, integration, and deployment outlines
```

## Getting started

1. Install frontend dependencies with `cd frontend && npm install`.
2. Install backend dependencies with `cd backend && npm install`.
3. Copy the relevant `.env.example` files to local `.env` files and supply
   credentials through your local environment. Do not commit credentials.
4. Start with the documentation links below before implementing application
   behavior. The current source files are scaffolding, not a complete application.

Convenience scripts are also available at the repository root; run
`npm run` there to list them.

## Documentation

- [Architecture](docs/architecture.md)
- [API documentation](docs/api-documentation.md)
- [Database schema](docs/database-schema.md)
- [Integration setup](docs/integrations-setup.md)
- [Deployment guide](docs/deployment-guide.md)
- [Supabase notes](supabase/README.md)
