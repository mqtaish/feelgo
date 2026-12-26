# Feelgo

Production-oriented language-learning platform with a React frontend and Spring Boot backend.

## Phase 1 foundation

- Frontend: React, TypeScript, Vite, Tailwind CSS
- Backend: Java 25 (LTS), Spring Boot 3.5, Spring Data JPA, Flyway
- Database: PostgreSQL 16
- Architecture: separate frontend and modular-monolith backend

## Run locally

Start PostgreSQL:

```powershell
docker compose up -d postgres
```

Start the backend:

```powershell
cd backend
mvn spring-boot:run
```

Start the frontend:

```powershell
cd frontend
npm run dev
```

The backend health endpoint is available at `http://localhost:8080/actuator/health`.
