# Grievance360

Grievance360 is an SIH 2026 prototype for unified institution-related complaint monitoring,
cross-bureau coordination and workflow intelligence.

## What’s in this branch

This branch contains the Phase 1 foundation: the React frontend, Spring Boot service, initial Flyway migration, and health endpoint. [PROJECT_SPEC.md](PROJECT_SPEC.md) describes the planned complaint workflow, routing, and analytics; it is not a list of shipped features.

## Tech Stack

### Frontend
- React + TypeScript + Vite
- Tailwind CSS v4 (via @tailwindcss/vite)
- React Router, Axios, Recharts

### Backend
- Java 21, Spring Boot 3.5.x, Maven
- Spring Web, Spring Security, Spring Data JPA, Validation
- PostgreSQL, Flyway

### API
- Base path: `/api/v1`

## Project Structure

```
grievance360/
├── frontend/   # React + Vite app
├── backend/    # Spring Boot app
├── docs/       # Documentation
└── README.md
```

## Prerequisites

- Node.js 20.19+ / 22.12+ (tested with Node 24.x)
- npm 11.x
- Java 21 (Temurin/Oracle)
- Maven 3.9.x
- PostgreSQL 17 running locally (or accessible)

## Environment Setup

Use [`.env.example`](.env.example) as a reference, then set the following variables in the shell or IDE that launches Maven. Spring Boot reads the process environment; placing an unexported `.env` file in the root is not enough. Keep real values out of Git.
   - `SPRING_DATASOURCE_URL`
   - `SPRING_DATASOURCE_USERNAME`
   - `SPRING_DATASOURCE_PASSWORD`
   - `SERVER_PORT` (default 8080)

## Running the Frontend

```bash
cd frontend
npm install
npm run dev
```

Build for production:
```bash
cd frontend
npm run build
```

## Running the Backend

Set `JAVA_HOME` to Java 21 if needed (Windows example):
```bash
set "JAVA_HOME=C:\path\to\jdk-21"
```

Run with Maven:
```bash
cd backend
mvn spring-boot:run
```

Run tests:
```bash
cd backend
mvn test
```

Health endpoint:
- `GET http://localhost:8080/api/v1/health`

## Database Migrations

Flyway migrations are in `backend/src/main/resources/db/migration/`. Migrations run automatically on startup when enabled.

## Notes

- Phase 1 only: foundation scaffolding, health endpoint, initial migration, tests/builds.
- No credentials are committed. Use environment variables only.
- Spring Boot is the authoritative owner of complaint state (per PROJECT_SPEC.md).
- Frontend and backend are independently runnable.
