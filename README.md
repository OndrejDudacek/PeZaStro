# PeZaStro CRM

PeZaStro is a web-based CRM built to help a small gardening and arborist business keep customer and job information organised. It brings customers, locations, contracts, jobs, contacts, and work descriptions together so the business can look up what was agreed and what work was done.

This project was developed as my 2025–2026 graduation (maturita) project. It started with a real business need: replacing scattered records and hard-to-recall pricing details with one purpose-built system.

## Project documents

The project report and presentation describe the goals, design decisions, development process, and results. The documents are in Czech.

- [Final presentation (PDF)](maturitaDocs/Final%20Prezentation.pdf)
- [Final project report (PDF)](maturitaDocs/Zaverecna%20zprava.pdf)
- Development reports:
  - [Output 1](maturitaDocs/Zprava%20k%20prvnimu%20vystupu.pdf)
  - [Output 2](maturitaDocs/Zprava%20k%20druhemu%20vystupu.pdf)
  - [Output 3](maturitaDocs/Zprava%20ke%20tretimu%20vystupu.pdf)
  - [Output 4](maturitaDocs/Zprava%20ke%20ctvrtemu%20vystupu.pdf)

The API is documented in [OpenAPI](server/openapi.yaml).

## Features

- Manage customers, locations, contracts, jobs, contacts, and job descriptions.
- Connect related records and filter records by their parent customer or contract.
- Authenticate users with password hashing and JSON Web Tokens.
- Protect the API with request validation, security headers, and rate limiting.
- Use either an in-memory data store or PostgreSQL.
- Create user accounts through a server-side command-line utility.

## Technology

- **Frontend:** Vue 3, TypeScript, Vue Router, Pinia, and Vite.
- **Backend:** Node.js, Express, and TypeScript.
- **Data:** TypeORM with PostgreSQL, plus in-memory repositories for development.
- **API:** REST endpoints described with OpenAPI.
- **Version control:** Git was used throughout development to track changes and the project's progress.

The backend separates API routes, business logic, and repository implementations. A dependency-injection container selects the in-memory or PostgreSQL repositories at startup.

## Run locally

Requirements: Node.js 20.19+ (or 22.12+) and npm. PostgreSQL is optional for starting the API; the default in-memory database is reset whenever the server restarts.

Install dependencies and start the backend:

```bash
cd server
npm install
npm run dev
```

In another terminal, start the frontend:

```bash
cd client
npm install
npm run dev
```

The API listens on `http://localhost:4321`; the frontend uses `http://localhost:4321/api/v1` by default. To point the frontend at another API URL, set `VITE_API_URL` in `client/.env`.

### PostgreSQL configuration

To use PostgreSQL, create `server/.env` and configure the database connection and a private JWT secret:

```dotenv
DB_TYPE=pg
PG_HOST=localhost
PG_PORT=5432
PG_DB=pezastro
JWT_SECRET=replace-with-a-long-random-secret
```

Create a login account against the configured database with:

```bash
cd server
npm run cli:createUser
```

For in-memory development, set `DB_TYPE=memory` or leave it unset. In-memory data does not persist between server runs.
