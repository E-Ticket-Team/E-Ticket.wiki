# System Architecture

## 1. Overview

The **Universal E-Ticketing Platform** implements a containerized **3-tier client-server architecture**:

- **Presentation Tier (`frontend/`):** React 18.3 + TypeScript SPA built with Vite 6, React Router 6, Tailwind CSS, GSAP, and Motion. Served in production by **Nginx 1.27 Alpine** (`:3000 -> :80`) or locally by Vite Dev Server (`:5173`).
- **Application Tier (`backend/`):** Modular **NestJS 10** REST API (`:4000`) exposing `/api/v1/*`, `/health`, `/`, and Swagger docs at `/api/docs`.
- **Data Tier (`postgres`):** **PostgreSQL 16 Alpine** (`:5432`) accessed via **Prisma ORM 5** with versioned SQL migrations and persistent volume `eticket_postgres_data`.

---

## 2. Technology Stack

- **Frontend:** React 18.3, TypeScript 5.6, Vite 6, React Router 6, Tailwind CSS 3.4, GSAP, Motion, Lucide React, `qrcode.react`, `jsqr`
- **Backend:** NestJS 10, TypeScript, Prisma ORM 5, `helmet`, `@nestjs/throttler`, `cookie-parser`, `bcryptjs`, `passport-jwt`, `google-auth-library`
- **Database:** PostgreSQL 16 (`eticket` database)
- **Deployment & CI/CD:** Docker, Docker Compose, Nginx 1.27 Alpine, GitHub Actions

---

## 3. Architecture Diagram

```mermaid
flowchart LR
    Client["Client Browser / Gate Camera Scanner"]
    Google["Google OAuth 2.0 / GIS"]

    subgraph DockerNetwork["Docker Network: eticket-network"]
        Nginx["Frontend Container (Nginx :80 -> Host :3000)"]
        API["Backend Container (NestJS API :4000)"]
        DB[("PostgreSQL 16 (:5432)")]
    end

    Client -->|"HTTP :3000 (SPA, /api/*, /health)"| Nginx
    Client -.->|"Google Sign-In"| Google
    Nginx -->|"Proxy /api/* & /health"| API
    API -.->|"Verify Google Token"| Google
    API -->|"Prisma ORM (:5432)"| DB
```

---

## 4. Frontend Architecture (`frontend/src/`)

- **Public & Guest Flows (`Layout`):**
  - `/` (`HomePage`), `/events` (`EventsPage`), `/events/:id` (`EventDetailPage` with guest & customer reservation), `/organization` (`OrganizationLandingPage`), `/checkout/:orderId` (`CheckoutPage` with countdown & guest token support).
- **Standalone Auth Flows:**
  - `/login`, `/register`, `/register/organization` (email/password, 1-click demo pills, Google Sign-In).
- **Authenticated Customer Flows:**
  - `/my-account`, `/my-tickets` (`TicketPassCard` with QR modal, SVG download, print), `/tickets`, `/tickets/:code`.
- **Standalone SaaS Workspaces (`DashboardShellLayout` / `OrganizerWorkspaceLayout`):**
  - **Gate Scanner (`/scanner`, `/organizer/scanner`):** Event-scoped QR check-in using `BarcodeDetector` + `jsqr` camera fallback and manual entry.
  - **Organizer Studio (`/organizer/*`):** KPIs, analytics charts, buyers list, event/tier CRUD, attendees, check-ins, and team gate staff assignment (`/organizer/team`).
  - **Admin Console (`/admin`):** Platform overview, event moderation, user/role creation & suspension, and global order/ticket monitors.

All API calls pass through `src/services/api.ts`, which sends `credentials: 'include'` for `HttpOnly` cookies, unwraps `{ success: true, data }` envelopes, and throws typed `ApiError` instances.

---

## 5. Backend Architecture (`backend/src/`)

`AppModule` wires global config validation, global `ThrottlerGuard`, `PrismaModule`, and 8 domain modules:

- **`AuthModule`:** `HttpOnly` cookie + Bearer JWT auth, public customer/organization registration, Google OAuth verification, `JwtAuthGuard`, `OptionalJwtAuthGuard`, `RolesGuard`.
- **`EventsModule`:** Paginated discovery, categories, owner-enforced CRUD, and deletion protection when orders/tickets exist.
- **`OrdersModule`:** `Serializable` transaction reservations, server-side minor-unit pricing, guest checkout tokens (`guestTokenHash`), lazy stale-order expiration, and cancel/refund inventory release.
- **`PaymentsModule`:** `PaymentProviderStrategy` (`MockPaymentProvider` + `KHQRPaymentProvider` stub), idempotency keys, HMAC-SHA256 webhook verification, and ticket issuance.
- **`TicketsModule`:** Ticket tier CRUD, `/tickets/my`, `/tickets/scanner/events`, authorized ticket lookup, and atomic `POST /tickets/validate` check-in.
- **`OrganizerModule`:** Revenue/sales analytics, buyers list, attendees, check-ins, and `SCANNER` team provisioning & event assignment.
- **`AdminModule`:** Platform overview, user directory/creation/updates, and global order/ticket monitors.
- **`HealthModule`:** `GET /health` PostgreSQL `SELECT 1` readiness probe with latency metrics.

---

## 6. Payment & QR Ticket Flows

1. **Order Reservation (`POST /api/v1/orders`):** Atomically decrements `TicketType.remainingQuantity` inside a `Serializable` transaction and sets `expiresAt = now + ORDER_RESERVATION_MINUTES`.
2. **Payment Settlement (`POST /api/v1/orders/:id/payment`):** Verifies owner or `x-guest-token`, executes `MockPaymentProvider` (or `KHQR` when configured), transitions `PENDING -> PAID`, and issues `Ticket` rows with unique `TKT-XXXXXX-XXXXXX` codes and SHA-256 `qrTokenHash` of signed `ETK1.<ticketCode>.<sig>` credentials.
3. **Gate Check-In (`POST /api/v1/tickets/validate`):** Verifies event access (`ADMIN`, event `ORGANIZER`, or `EventScanner`), validates `ETK1.` signature + `qrTokenHash`, and executes `updateMany({ where: { id, status: 'VALID' }, data: { status: 'USED', usedAt, checkedInById } })` so concurrent scans are rejected with `409 Conflict`.

---

## 7. Security, Containers & CI/CD

- **Middleware:** `helmet`, `cookie-parser`, credentialed CORS, strict `ValidationPipe`, and `@nestjs/throttler`.
- **Docker Startup:** `backend/docker-entrypoint.sh` executes `npx prisma migrate deploy` before launching NestJS as unprivileged `USER node`.
- **Nginx Proxy:** Routes `/api/` and `/health` to `http://backend:4000` and serves static SPA assets with `try_files $uri $uri/ /index.html`.
- **CI Pipeline (`.github/workflows/ci.yml`):** Automated `backend-ci` (build, unit tests, PostgreSQL E2E tests), `frontend-ci` (typecheck, build), and `docker-ci` (full-stack Compose health verification).

---

## 8. Implementation Status

**Status:** Implemented and verified across backend, frontend, database migrations, Docker Compose, and GitHub Actions CI on `main`. See [`docs/architecture.md`](https://github.com/E-Ticket-Team/E-Ticket/blob/main/docs/architecture.md) for full Mermaid ERDs and sequence diagrams.
