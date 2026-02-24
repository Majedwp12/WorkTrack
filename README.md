# WorkTrack

WorkTrack is a full-stack attendance and workforce tracking system built with a FastAPI backend and a React frontend.
The project focuses on role-based authentication, employee-company membership workflows, shift punch in/out, and employee analytics dashboards.

## About This Repository

This repository is published to showcase the project architecture, implemented features, and technical scope.
The primary source code is maintained in a private repository.

## Implemented Features

- Modular backend API with `FastAPI + SQLAlchemy Async + PostgreSQL`
- JWT authentication (access/refresh) with `token_version`-based global session invalidation
- Multi-role access model: `ADMIN`, `COMPANY_ADMIN`, `EMPLOYEE`
- Employee join workflow via `join_code` with approve/reject flow by company admin
- Employee leave-company request flow with company admin approval/rejection
- Shift punch in/out flow with optional geo-location validation
- Employee analytics dashboard backed by 9 reporting endpoints
- Database migrations using Alembic (base schema + location policy + request tables)
- Seed/import scripts for admin, employees, and shifts for faster local setup
- Frontend layer with `React + TypeScript + Vite + Tailwind`, route protection, token handling, and dashboard UI

## Project Architecture

- `WorkTrack-B`: Backend (API, business logic, database, migrations, data tools)
- `WorkTrack-F/frontend`: Frontend (auth UI, protected routes, initial dashboard)

Key structure:

```text
WorkTrack/
├── WorkTrack-B/
│   ├── routers/        # API endpoints
│   ├── models/         # SQLAlchemy models
│   ├── schemas/        # Pydantic schemas
│   ├── services/       # security, validation, reporting
│   ├── alembic/        # migrations
│   └── utils/          # scripts (seed/import)
└── WorkTrack-F/
    └── frontend/
        └── src/        # React app
```

## Technical Highlights

### 1) Backend API Engineering

- Around `23` operational endpoints across `auth/company/employee/workshift/employee_stats`.
- Unified login/refresh/logout endpoints.
- Input validation, error handling, and dependency-based access control.

### 2) Authentication & Security

- JWT claims include role and company context.
- Password hashing with `bcrypt/passlib`.
- Token misuse mitigation with `token_version` and full invalidation on logout.

### 3) Business Workflow

- Company registration with automatic `COMPANY_ADMIN` creation.
- Membership and leave requests with `PENDING / APPROVED / REJECTED` states.
- Domain-level guards to prevent duplicate or conflicting operations.

### 4) Attendance & Analytics

- Automatic IN/OUT decision based on last user event.
- Location-aware attendance validation using `geopy` and company policy.
- Analytics endpoints:
  - `yesterday-shift`
  - `contribution-chart`
  - `average-times`
  - `weekly-work-hours`
  - `top-attendance-days`
  - `week-comparison`
  - `weekly-details-comparison`
  - `dashboard-summary`
  - `edit-shift`

### 5) Frontend Engineering

- React Router with protected routes (`ProtectedRoute`).
- Token persistence and refresh logic in Axios interceptors.
- Data fetching with React Query.
- Initial auth/dashboard UI and interactive work-status component.

## Tech Stack

- Backend: `Python 3.12`, `FastAPI`, `SQLAlchemy Async`, `Alembic`, `PostgreSQL`, `Pydantic v2`, `Uvicorn`
- Security: `python-jose`, `passlib`, `bcrypt`
- Data/Reports: `pandas`, `numpy`, `jdatetime`
- Frontend: `React 19`, `TypeScript`, `Vite`, `Tailwind CSS`, `React Query`, `Axios`, `React Router`
- DevOps: `Docker`, `docker-compose`

## Quick Start (Development)

### Backend

```bash
cd WorkTrack-B
docker compose -f docker-compose.dev.yml up --build
```

Services:

- API: `http://localhost:8000`
- PostgreSQL: `localhost:5433`
- pgAdmin: `http://localhost:5050`

### Frontend

```bash
cd WorkTrack-F/frontend
npm install
npm run dev
```

## Current Status

- Backend: core attendance workflows and reporting endpoints are implemented and operational.
- Frontend: initial dashboard and auth flow are implemented and ready for deeper API integration.
