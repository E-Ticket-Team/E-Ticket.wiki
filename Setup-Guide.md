# Setup Guide

This guide explains how to run the **Universal E-Ticketing Platform** using Docker Compose or a local Node.js + PostgreSQL environment.

---

## 1. Prerequisites

- **Git**
- **Node.js 20 LTS** (v18+ supported; CI runs Node 20) and **npm**
- **Docker Desktop** (recommended for full-stack startup or running PostgreSQL)
- **PostgreSQL 14+** (only needed locally if not using Docker Postgres)

Verify tools in PowerShell or bash:
```bash
git --version
node --version
npm --version
docker --version
```

---

## 2. Clone & Repository Structure

```bash
git clone https://github.com/E-Ticket-Team/E-Ticket.git
cd E-Ticket
```

```text
E-Ticket/
├── .github/workflows/ci.yml   # CI pipeline (backend-ci, frontend-ci, docker-ci)
├── .env.example               # Root environment template
├── docker-compose.yml         # Production-style stack (Postgres 16 + NestJS + Nginx)
├── docker-compose.dev.yml     # Development Compose with hot-reload volumes
├── backend/                   # NestJS API + Prisma ORM + Jest/Supertest
├── frontend/                  # React 18 + Vite + Tailwind + Vitest
├── docs/                      # Architecture, API contracts, requirements, audit & report
└── infra/                     # Nginx configuration & infra documentation
```

---

## 3. Option A: Full Stack with Docker Compose (Recommended)

```bash
# 1. Create environment file
cp .env.example .env

# 2. Build and start PostgreSQL, Backend, and Frontend (Nginx)
docker compose up -d --build

# 3. Verify services are healthy
docker compose ps
```

### Service URLs
- **Frontend UI:** `http://localhost:3000`
- **Backend API:** `http://localhost:4000`
- **API Health Check:** `http://localhost:4000/health` (or `http://localhost:3000/health`)
- **Swagger Docs:** `http://localhost:4000/api/docs`

### Optional: Seed Demo Data in Docker
```bash
docker compose exec backend npx ts-node prisma/seed.ts
```

To stop containers:
```bash
docker compose down
```

*(For containerized development with hot reload, run `docker compose -f docker-compose.dev.yml up --build`.)*

---

## 4. Option B: Local Development Setup

### Step 1: Start PostgreSQL & Configure Environment
```bash
# Start only PostgreSQL via Docker (or use local PostgreSQL)
docker compose up -d postgres

# Copy environment templates
cp .env.example .env
cp backend/.env.example backend/.env
```

Key environment variables (see `.env.example`):
- `DATABASE_URL="postgresql://postgres:postgres@localhost:5432/eticket?schema=public"`
- `PORT=4000`, `API_PREFIX=api/v1`, `CORS_ORIGIN=*`
- `JWT_SECRET`, `JWT_EXPIRES_IN=7d`, `QR_SIGNING_SECRET`
- `COOKIE_SECURE=false` (set `true` behind HTTPS in production)
- `ORDER_RESERVATION_MINUTES=15`
- `GOOGLE_CLIENT_ID=` and `VITE_GOOGLE_CLIENT_ID=` (optional, for Google Sign-In)

### Step 2: Setup & Run Backend (`backend/`)
```bash
cd backend
npm install
npx prisma generate
npx prisma migrate deploy    # Applies migrations under prisma/migrations/
npm run prisma:seed          # Optional: seeds 4 accounts, 6 events, and sample ticket TKT-2026-VIP-001
npm run start:dev
```
Backend runs on `http://localhost:4000` with Swagger at `http://localhost:4000/api/docs`.

### Step 3: Setup & Run Frontend (`frontend/`)
In a separate terminal:
```bash
cd frontend
npm install
npm run dev
```
Frontend runs on `http://localhost:5173` and Vite proxies `/api` and `/health` to `http://localhost:4000`.

---

## 5. Seeded Demo Accounts

Running `npm run prisma:seed` creates four test accounts (all using password `Password123!`, also available as 1-click pills on `/login`):

| Role | Email | Workspace |
|---|---|---|
| `ADMIN` | `admin@eticket.com` | `/admin` |
| `ORGANIZER` | `organizer@eticket.com` | `/organizer` |
| `SCANNER` | `scanner@eticket.com` | `/scanner` |
| `CUSTOMER` | `customer@eticket.com` | `/events` |

Sample issued ticket: **`TKT-2026-VIP-001`** (`VALID`).

---

## 6. Running Tests & Builds

```bash
# Backend unit, E2E, and build
cd backend
npm test
npm run test:e2e
npm run build

# Frontend typecheck, unit/component tests, and build
cd frontend
npm run typecheck
npm test
npm run build
```

---

## 7. Troubleshooting

- **Port conflict (`3000`, `4000`, `5432`):** Update `FRONTEND_PORT`, `BACKEND_PORT`, or `DB_PORT` in root `.env` when using Docker Compose.
- **Database connection failed:** Confirm PostgreSQL is running (`docker compose ps`) and `DATABASE_URL` matches host/port/credentials.
- **Google Sign-In shows not configured:** Set `GOOGLE_CLIENT_ID` in `.env` (and `VITE_GOOGLE_CLIENT_ID` if running Vite separately) and restart the backend.
- **Prisma engine on Windows/Alpine:** Always run `npx prisma generate` after `npm install` or schema changes.
