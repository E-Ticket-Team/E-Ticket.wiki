# Security and Team Workflow

## 1. Overview

This document defines the implemented security controls, team responsibilities, Git branching workflow, testing standards, and release process for the **Universal E-Ticketing Platform**.

---

## 2. Implemented Security Requirements

### Authentication & Session Security
- Passwords are hashed with `bcryptjs` (`10` salt rounds) and excluded from all API projections (`SAFE_USER_SELECT`).
- Authentication supports `HttpOnly` cookies (`eticket_access_token`, `sameSite: 'lax'`, `COOKIE_SECURE` configurable for HTTPS) as well as `Authorization: Bearer` tokens.
- Google OAuth tokens are verified server-side against `GOOGLE_CLIENT_ID` (`google-auth-library`).
- Suspended users (`isActive === false`) are blocked at login, Google Sign-In, and JWT validation.
- Public registration strictly limits `role` to `CUSTOMER` or `ORGANIZER`.

### Authorization & Input Validation
- Backend guards (`JwtAuthGuard`, `RolesGuard`) and service ownership checks enforce RBAC (`ADMIN`, `ORGANIZER`, `SCANNER`, `CUSTOMER`) on every protected endpoint.
- Global `ValidationPipe` enforces `whitelist: true`, `forbidNonWhitelisted: true`, and `transform: true`.
- `helmet`, `cookie-parser`, and credentialed CORS are enabled in `backend/src/main.ts`.
- `@nestjs/throttler` enforces global (200 req/min) and tighter route-specific rate limits on auth, payments, and ticket validation.

### Order, Payment & QR Ticket Security
- Prices and order totals are calculated server-side in integer cents (`money.util.ts`) inside `Serializable` transactions.
- Payment webhooks verify HMAC-SHA256 `x-webhook-signature` headers using `crypto.timingSafeEqual`; payment requests enforce unique `idempotencyKey`.
- Guest order access uses 32-byte random `guestToken` values stored only as SHA-256 `guestTokenHash`.
- QR passes encode `ETK1.<ticketCode>.<sig>` signed with HMAC-SHA256 (`QR_SIGNING_SECRET`), storing only `qrTokenHash` in PostgreSQL.
- Gate check-in verifies event authorization (`EventScanner` or event owner/admin) and executes an atomic `updateMany({ where: { id, status: 'VALID' } })` to prevent duplicate or race-condition entry.

---

## 3. GitHub Repository Security

- Never commit `.env` files, real passwords, `JWT_SECRET`, `QR_SIGNING_SECRET`, OAuth secrets, or database credentials.
- Only placeholder templates (`.env.example`, `backend/.env.example`, `frontend/.env.example`) are committed to Git.
- Rotate any accidentally exposed secret immediately.
- Docker backend containers run as the non-root `node` user (`backend/Dockerfile`).

---

## 4. Team Members and Responsibilities

| Team Member | Role | Responsibilities |
|---|---|---|
| **SRENG Sophea** | Project Manager | Task planning, team coordination, documentation, and release management |
| **THA Channthy** | Backend Engineer | NestJS APIs, authentication, Google OAuth, and backend business logic |
| **LORN DaVid** | Backend Engineer | Prisma database design, orders, payments, and ticket validation logic |
| **NETHNIB Sovannarath** | Frontend Developer | React + TypeScript UI, dashboards, guest checkout, and API integration |
| **THAI Phanet** | QA & DevOps Specialist | Automated tests, Docker Compose, Nginx proxy, and GitHub Actions CI/CD |

---

## 5. Git Branching & Pull Request Workflow

- `main` — stable, reviewed, CI-verified code.
- `feat/...` — new feature branches.
- `fix/...` — bug fix branches.
- `dev-*` — developer integration branches (also covered by CI triggers).

### Pull Request Steps
1. Create or pick a GitHub Issue.
2. Branch off `main` (`git checkout -b feat/<topic>`).
3. Implement changes and run tests locally.
4. Commit with clear Conventional Commit messages (e.g., `feat:`, `fix:`, `docs:`, `test:`).
5. Push branch and open a Pull Request to `main`.
6. Ensure GitHub Actions CI (`backend-ci`, `frontend-ci`, `docker-ci`) passes and address review comments before merging.

---

## 6. Testing & Code Quality Checks

Run these checks before opening or merging a PR:

```bash
# Backend
cd backend
npm run build
npm test
npm run test:e2e    # Requires PostgreSQL

# Frontend
cd frontend
npm run typecheck
npm test
npm run build
```

---

## 7. Release & Deployment Checklist

- Confirm Prisma migrations under `backend/prisma/migrations/` apply cleanly (`npx prisma migrate deploy`).
- Set strong production `JWT_SECRET` and `QR_SIGNING_SECRET` values.
- Enable `COOKIE_SECURE=true` behind HTTPS and restrict `CORS_ORIGIN` to production origins.
- Verify `docker compose up -d --build` health checks (`/health` and `/`).
- Update `README.md`, `docs/`, and Wiki pages to match released behavior.

---

## 8. Status

**Status:** Active team workflow and implemented security baseline on `main`.
