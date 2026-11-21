# Universal E-Ticketing Platform

Welcome to the official Wiki for the **Universal E-Ticketing Platform**, a full-stack web application for discovering events, reserving and purchasing digital tickets (for both registered users and guest buyers), processing payments, issuing cryptographically signed QR passes, and validating gate entry atomically.

## 1. Project Overview

The platform supports concerts, festivals, conferences, marathons, culinary/cinema nights, workshops, and live entertainment venues across dedicated public, customer, organizer studio, gate scanner, and admin workspaces.

### Main Objectives

- Enable organizers to create, publish, and manage events and pricing tiers.
- Allow customers and guest buyers to discover events and reserve/purchase tickets with zero login friction.
- Prevent overselling using `Serializable` database transactions, conditional inventory decrements, and reservation expiration.
- Issue unique non-sequential ticket codes and HMAC-SHA256 signed `ETK1.` QR-code passes after payment confirmation.
- Prevent duplicate or concurrent gate entry via atomic single-entry ticket validation and event-scoped scanner permissions.
- Provide real-data SaaS dashboards for organizers, gate staff, and platform administrators.

## 2. Technology Stack

| Component | Technology |
|---|---|
| **Frontend** | React 18.3, TypeScript 5.6, Vite 6, React Router 6, Tailwind CSS 3.4, GSAP & Motion, `qrcode.react`, `jsqr` |
| **Backend** | NestJS 10, TypeScript, Prisma ORM 5, `helmet`, `@nestjs/throttler`, `cookie-parser`, `bcryptjs`, `passport-jwt`, `google-auth-library` |
| **Database** | PostgreSQL 16 (UUID v4 keys, `DECIMAL(10, 2)` money columns, versioned Prisma migrations) |
| **API Docs** | Swagger / OpenAPI (`GET /api/docs`) |
| **Testing** | Jest + Supertest (backend unit & E2E), Vitest + React Testing Library (frontend) |
| **Containers & Proxy** | Docker, Docker Compose, Nginx 1.27 Alpine (SPA routing + `/api/` & `/health` reverse proxy) |
| **CI/CD & Source Control** | Git, GitHub, GitHub Actions (`.github/workflows/ci.yml`) |

## 3. Key Platform Features

- **Public Event Catalog & Discovery:** Server-side paginated listing (`/` and `/events`) with search, category filtering, date filtering, sorting, and automatic hiding of `DRAFT` events from public users.
- **Dual Authentication & Google OAuth 2.0:** Supports both `HttpOnly` session cookies (`eticket_access_token`) and `Authorization: Bearer` JWT tokens, email/password registration (`CUSTOMER` and `ORGANIZER` only), and Google Identity Services sign-in (`POST /api/v1/auth/google`).
- **Guest & Authenticated Checkout:** Guests can reserve and pay for tickets using name, email, optional phone, and a cryptographic `guestToken` (`x-guest-token` / `?token=`), while logged-in customers manage passes in `/my-tickets` and orders in `/my-account`.
- **Atomic Inventory & Reservation TTL:** Reserves tickets inside `Serializable` transactions with integer minor-unit calculations (`money.util.ts`) and automatically releases expired `PENDING` holds after `ORDER_RESERVATION_MINUTES` (default 15 minutes).
- **Payment Abstraction & Webhooks:** `PaymentProviderStrategy` with `MockPaymentProvider` (`MOCK` for dev/QA), `KHQRPaymentProvider` (documented NBC Bakong stub), idempotency key replay protection, and HMAC-SHA256 verified webhooks.
- **Signed QR Passes & Gate Scanner:** Generates `TKT-XXXXXX-XXXXXX` codes and `ETK1.<ticketCode>.<sig>` QR credentials (persisting only SHA-256 `qrTokenHash`). Gate staff use `/scanner` with camera scanning (`BarcodeDetector` + `jsqr` fallback) or manual entry.
- **Organizer Studio & Admin Console:** Dedicated sidebar workspaces for organizer revenue analytics, buyers list, event/tier CRUD, attendees, check-ins, and gate staff team management (`/organizer/*`), plus system-wide moderation and user/role control (`/admin`).

## 4. Team Members

| Member | Role |
|---|---|
| **SRENG Sophea** | Project Manager |
| **THA Channthy** | Backend Engineer |
| **LORN DaVid** | Backend Engineer |
| **NETHNIB Sovannarath** | Frontend Developer |
| **THAI Phanet** | QA & DevOps Specialist |

## 5. User Roles & Workspaces

| Role | Access & Primary Routes |
|---|---|
| **Guest (Unauthenticated)** | Browse `/`, `/events`, `/events/:id`, `/organization`, and complete guest checkout at `/checkout/:orderId` |
| **`CUSTOMER`** | Purchase tickets, cancel/refund unused orders, view QR passes at `/my-tickets`, manage orders at `/my-account`, inspect own tickets at `/tickets/:code` |
| **`ORGANIZER`** | Create/manage own events and tiers, view analytics, buyers, attendees, check-ins, manage gate staff (`/organizer/*`), and scan own events (`/organizer/scanner`, `/scanner`) |
| **`SCANNER`** | Access assigned gate events and validate QR tickets at `/scanner` (ticket purchasing disabled) |
| **`ADMIN`** | Full system oversight at `/admin`: overview KPIs, user/role creation & suspension, event moderation, and global order/ticket monitors |

## 6. Repository Structure

```text
E-Ticket/
├── .github/workflows/ci.yml   # GitHub Actions CI (backend-ci, frontend-ci, docker-ci)
├── .env.example               # Shared environment template
├── docker-compose.yml         # Full-stack Docker orchestration (Postgres, Backend, Frontend/Nginx)
├── docker-compose.dev.yml     # Development Compose with live-reload mounts
├── backend/                   # NestJS 10 API, Prisma schema & migrations, seed, Jest & E2E tests
├── frontend/                  # React 18 + Vite SPA, Ivory/Emerald/Forest UI, Vitest suite
├── docs/                      # architecture.md, api-contracts.md, requirements.md, audit & report
└── infra/                     # Nginx reverse proxy config and infrastructure docs
```

## 7. Quick Start

### Docker Compose (Recommended)
```bash
cp .env.example .env
docker compose up -d --build
```
- **Frontend UI:** `http://localhost:3000`
- **Backend API & Swagger:** `http://localhost:4000` and `http://localhost:4000/api/docs`
- **Health Check:** `http://localhost:4000/health` (or `http://localhost:3000/health`)

### Seeded Demo Accounts (`npm run prisma:seed`)
All four demo accounts use password `Password123!`:
- `admin@eticket.com` (`ADMIN`)
- `organizer@eticket.com` (`ORGANIZER`)
- `scanner@eticket.com` (`SCANNER`)
- `customer@eticket.com` (`CUSTOMER`)

Sample issued ticket: **`TKT-2026-VIP-001`** (`VALID`). See [[Setup Guide]] for full local setup steps.

## 8. Ticket Purchase & Gate Validation Lifecycle

1. **Reserve (`POST /api/v1/orders`):** Validates published event window, decrements `TicketType.remainingQuantity` atomically, creates a `PENDING` order (`expiresAt = now + 15m`), and returns `guestToken` if unauthenticated.
2. **Pay (`POST /api/v1/orders/:id/payment`):** Verifies ownership or `x-guest-token`, enforces `idempotencyKey`, executes the payment provider (`MOCK`), marks the order `PAID`, and issues `Ticket` rows (`VALID`) with `qrTokenHash`.
3. **Cancel / Refund (`POST /api/v1/orders/:id/cancel`):** Cancels `PENDING` orders or refunds unused `PAID` orders and restores `remainingQuantity` once via `inventoryReleased`.
4. **Gate Check-In (`POST /api/v1/tickets/validate`):** Verifies actor authorization (`ADMIN`, event `ORGANIZER`, or assigned `EventScanner`), validates `ETK1.` credential when scanned, and atomically updates `VALID -> USED` with `usedAt` and `checkedInById` (duplicate scans return `409 Conflict`).

## 9. Development Workflow

1. Create or select a GitHub Issue describing the task and acceptance criteria.
2. Create a feature or fix branch from `main` (e.g., `feat/...`, `fix/...`, `dev-*`).
3. Implement the changes locally and run backend/frontend tests and typechecks.
4. Open a Pull Request targeting `main` and wait for GitHub Actions CI (`backend-ci`, `frontend-ci`, `docker-ci`).
5. Address code review feedback and ensure all checks pass.
6. Merge approved changes into `main`.
7. Keep repository `docs/`, `README.md`, and Wiki pages synchronized with any API, schema, or UI changes.

## 10. Delivered Scope & Roadmap

### Delivered in Current `main`
- Dual `HttpOnly` cookie + Bearer JWT auth, Google OAuth 2.0 Sign-In, and RBAC (`ADMIN`, `ORGANIZER`, `CUSTOMER`, `SCANNER`)
- Public event catalog, pagination/filtering/sorting, and owner-enforced event & ticket-tier CRUD
- Guest and authenticated checkout with `Serializable` inventory reservations and expiration release
- Pluggable payment service (`MockPaymentProvider`, `KHQRPaymentProvider` interface stub, idempotency, HMAC webhooks)
- HMAC-SHA256 `ETK1.` QR passes, camera + manual gate validation, and duplicate-scan protection
- SaaS Organizer Studio (analytics, buyers list, attendees, check-ins, team scanner management) and Admin Console
- Automated Jest unit tests, self-contained Supertest E2E suite, Vitest component tests, Docker Compose, and GitHub Actions CI

### Planned Post-MVP Enhancements
- Live NBC Bakong KHQR integration (once merchant credentials are provisioned)
- Background `@nestjs/schedule` cron worker for zero-traffic reservation sweeping
- Interactive seat maps and browser E2E automation (Playwright)

## 11. Documentation Pages

- [[Setup Guide]] — Local, Docker Compose, environment variables, seeding, and test commands
- [[System Architecture]] — 3-tier Docker/Nginx/NestJS/PostgreSQL architecture and runtime flows
- [[Database Design]] — Prisma schema, ERD, 8 tables, enums, migrations, and inventory semantics
- [[API Documentation]] — Complete REST endpoints, envelopes, auth transport, and status codes
- [[Authentication and Permissions]] — Cookie/Bearer JWT, Google OAuth, guest tokens, and RBAC matrix
- [[Security and Team Workflow]] — Security controls, Git workflow, PR checklist, and team roles

## 12. Project Status

**Current Phase:** Full-stack platform implemented and integrated on `main` (ready for demo, QA verification, and live KHQR credential integration).
