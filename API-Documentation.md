# API Documentation

## 1. Overview

This document describes the implemented REST API for the **Universal E-Ticketing Platform**.

- **Direct Backend Base URL (development):** `http://localhost:4000/api/v1`
- **Proxied Base URL (Docker / Nginx):** `http://localhost:3000/api/v1`
- **Interactive Swagger UI:** `http://localhost:4000/api/docs`
- **Format:** JSON (`Content-Type: application/json`)
- **Status:** Implemented and active on `main`.

### Standard Response Envelopes

All `/api/v1/*` routes are wrapped by `TransformInterceptor` (excluding `GET /health`):

```json
{
  "success": true,
  "data": { "...": "..." },
  "timestamp": "2026-11-22T02:00:00.000Z"
}
```

Errors are formatted by `AllExceptionsFilter` and `HttpExceptionFilter`:

```json
{
  "success": false,
  "statusCode": 400,
  "error": "Bad Request",
  "message": "Validation failed or descriptive message",
  "timestamp": "2026-11-22T02:00:00.000Z",
  "path": "/api/v1/auth/login",
  "method": "POST"
}
```

---

## 2. Authentication & Guest Transport

Protected endpoints accept **either**:
- `HttpOnly` session cookie `eticket_access_token` (set automatically on login, registration, and Google sign-in), **or**
- `Authorization: Bearer <accessToken>` header.

Guest order and payment endpoints accept the order's `guestToken` via:
- `x-guest-token: <guestToken>` header, **or**
- `?token=<guestToken>` query parameter.

---

## 3. Root & Health Endpoints

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/` | Public | API name, version, status, and quick links |
| `GET` | `/health` | Public | Live PostgreSQL connectivity (`SELECT 1`), latency (`latencyMs`), uptime, and environment |
| `GET` | `/api/docs` | Public | Swagger / OpenAPI interactive documentation |

---

## 4. Authentication Endpoints (`/api/v1/auth`)

| Method | Endpoint | Auth / Rate Limit | Purpose |
|---|---|---|---|
| `POST` | `/api/v1/auth/register/customer` | Public (10/min) | Register a `CUSTOMER` account |
| `POST` | `/api/v1/auth/register/organization` | Public (10/min) | Register an `ORGANIZER` account (`organizationName` required) |
| `POST` | `/api/v1/auth/register` | Public (10/min) | Unified registration restricted to `CUSTOMER` or `ORGANIZER` |
| `POST` | `/api/v1/auth/login` | Public (15/min) | Sign in with email & password; sets `HttpOnly` cookie and returns JWT |
| `GET` | `/api/v1/auth/google/config` | Public | Returns `{ enabled: boolean, clientId: string \| null }` |
| `POST` | `/api/v1/auth/google` | Public (15/min) | Verify Google ID token (`credential`) or `accessToken` server-side and sign in / register (`CUSTOMER` or `ORGANIZER`) |
| `POST` | `/api/v1/auth/logout` | Public | Clear `eticket_access_token` session cookie |
| `GET` | `/api/v1/auth/me` | JWT | Get authenticated user profile (password omitted) |
| `GET` | `/api/v1/auth/profile` | JWT | Alias for `/api/v1/auth/me` |

---

## 5. Event Endpoints (`/api/v1/events`)

| Method | Endpoint | Auth / Roles | Purpose |
|---|---|---|---|
| `GET` | `/api/v1/events/categories` | Public | List distinct categories for `PUBLISHED` events |
| `GET` | `/api/v1/events` | Optional JWT | Paginated event catalog (`page`, `limit`, `search`, `category`, `status`, `startAfter`, `endBefore`, `sortBy`, `sortOrder`, `mine`) |
| `GET` | `/api/v1/events/:id` | Optional JWT | Event details + ticket tiers (`DRAFT`/`CANCELLED` visible only to owner or `ADMIN`) |
| `POST` | `/api/v1/events` | `ORGANIZER`, `ADMIN` | Create an event (`organizerId` derived from authenticated user) |
| `PATCH` | `/api/v1/events/:id` | Owner `ORGANIZER`, `ADMIN` | Update event details or status |
| `DELETE` | `/api/v1/events/:id` | Owner `ORGANIZER`, `ADMIN` | Delete event (`204 No Content`; blocked with `409` if orders or tickets exist) |

---

## 6. Ticket Type & Validation Endpoints (`/api/v1/tickets`)

| Method | Endpoint | Auth / Roles | Purpose |
|---|---|---|---|
| `POST` | `/api/v1/tickets/types` | Owner `ORGANIZER`, `ADMIN` | Create a ticket tier for an event (`remainingQuantity` initialized to `totalQuantity`) |
| `PATCH` | `/api/v1/tickets/types/:id` | Owner `ORGANIZER`, `ADMIN` | Update tier (`totalQuantity` cannot drop below already reserved/sold count) |
| `DELETE` | `/api/v1/tickets/types/:id` | Owner `ORGANIZER`, `ADMIN` | Delete unused tier (`204 No Content`; blocked if orders or tickets exist) |
| `GET` | `/api/v1/tickets/types/event/:eventId` | Optional JWT | List ticket tiers for an event |
| `GET` | `/api/v1/tickets/my` | JWT | List issued digital tickets belonging to the current user (with `qrPayload`) |
| `GET` | `/api/v1/tickets/scanner/events` | `ADMIN`, `ORGANIZER`, `SCANNER` | List events the caller is authorized to check in |
| `GET` | `/api/v1/tickets/validate` | Public | Validation endpoint usage hint |
| `GET` | `/api/v1/tickets/:code` | JWT (Owner / Organizer / Assigned Scanner / Admin) | Retrieve ticket details and `qrPayload` by `ticketCode` |
| `POST` | `/api/v1/tickets/validate` | `ADMIN`, `ORGANIZER`, `SCANNER` (60/min) | Atomically validate `ticketCode` (raw code or `ETK1.` payload) and optional `eventId`; marks `USED` (`409` if already used) |

---

## 7. Order & Payment Endpoints

### Orders (`/api/v1/orders`)
| Method | Endpoint | Auth / Access | Purpose |
|---|---|---|---|
| `POST` | `/api/v1/orders` | Optional JWT (User or Guest) | Atomically reserve inventory (`items: [{ ticketTypeId, quantity }]`, max 20/tier). Guests supply `guestName`, `guestEmail`, optional `guestPhone` and receive a one-time `guestToken` |
| `GET` | `/api/v1/orders` | JWT | List authenticated user's orders (auto-expires stale `PENDING` holds) |
| `GET` | `/api/v1/orders/:id` | Owner JWT, `ADMIN`, or `guestToken` | Get order details, items, payment attempts, and issued tickets |
| `POST` | `/api/v1/orders/:id/cancel` | Owner JWT, `ADMIN`, or `guestToken` | Cancel a `PENDING` order or refund an unused `PAID` order and release inventory once |

### Payments (`/api/v1`)
| Method | Endpoint | Auth / Access | Purpose |
|---|---|---|---|
| `POST` | `/api/v1/orders/:id/payment` | Owner JWT, `ADMIN`, or `guestToken` (20/min) | Process payment (`provider`: `MOCK` \| `KHQR`, optional `idempotencyKey`, `simulateOutcome`: `SUCCEEDED` \| `FAILED`) and issue QR tickets on success |
| `GET` | `/api/v1/orders/:id/payment` | Owner JWT, `ADMIN`, or `guestToken` | Check payment status and attempt history for an order |
| `POST` | `/api/v1/payments/webhook` | `x-webhook-signature` (HMAC-SHA256) | Idempotent payment callback verified against `QR_SIGNING_SECRET` |

> **Payment Provider Note:** `MockPaymentProvider` (`MOCK`) handles local/QA simulation; `KHQRPaymentProvider` (`KHQR`) currently returns `501 Not Implemented` until live NBC Bakong merchant credentials are configured.

---

## 8. Organizer & Team Endpoints (`/api/v1/organizer`)

All endpoints require `JWT` and role `ORGANIZER` or `ADMIN` (scoped to events owned by the organizer unless `ADMIN`).

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/v1/organizer/dashboard` | Summary KPIs (`grossRevenue`, `refundedAmount`, `netRevenue`, `ticketsSold`, `checkInRate`), `salesOverTime`, and `eventBreakdown` |
| `GET` | `/api/v1/organizer/orders` | List orders referencing the organizer's events (including guest buyer fields) |
| `GET` | `/api/v1/organizer/events/:eventId/analytics` | Per-event tier breakdown, revenue, and check-in metrics |
| `GET` | `/api/v1/organizer/events/:eventId/attendees` | Filterable attendee list (`?search=`, `?ticketTypeId=`, `?status=`) |
| `GET` | `/api/v1/organizer/events/:eventId/check-ins` | Gate check-in log for an event |
| `GET` | `/api/v1/organizer/events/:eventId/scanners` | List `SCANNER` accounts assigned to an event |
| `POST` | `/api/v1/organizer/events/:eventId/scanners` | Assign an existing `SCANNER` user by `email` |
| `DELETE` | `/api/v1/organizer/events/:eventId/scanners/:userId` | Revoke scanner assignment (`204 No Content`) |
| `GET` | `/api/v1/organizer/team` | List all gate staff and their assigned events across the organization |
| `POST` | `/api/v1/organizer/team` | Assign existing `SCANNER` or create a new `SCANNER` user (`email`, optional `firstName`, `lastName`, `password`, `eventIds[]`) |
| `DELETE` | `/api/v1/organizer/team/:userId` | Revoke gate access across all organizer events (or single `?eventId=`) (`204 No Content`) |

---

## 9. Admin Endpoints (`/api/v1/admin`)

All endpoints require `JWT` and role `ADMIN`.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/v1/admin/overview` | Platform KPIs (`users.byRole`, `events`, `orders`, `tickets`) and 14-day `salesOverTime` |
| `GET` | `/api/v1/admin/users` | Paginated user directory (`page`, `limit`, `role`, `search`) |
| `POST` | `/api/v1/admin/users` | Create a user with any `Role` (`ADMIN`, `ORGANIZER`, `CUSTOMER`, `SCANNER`) |
| `PATCH` | `/api/v1/admin/users/:id` | Update user `role` or `isActive` (blocks self-suspension and self-demotion) |
| `GET` | `/api/v1/admin/orders` | Paginated platform orders (`page`, `limit`, `status`, `search`) |
| `GET` | `/api/v1/admin/tickets` | Paginated platform tickets (`page`, `limit`, `status`, `search`) |

---

## 10. Standard Error Status Codes

| Status | Meaning |
|---|---|
| `400` | Bad Request / DTO validation failure / invalid state transition |
| `401` | Unauthenticated, invalid credentials, suspended account, or invalid guest/webhook token |
| `403` | Forbidden (insufficient role or resource ownership) |
| `404` | Resource not found |
| `409` | Conflict (duplicate email, insufficient ticket inventory, duplicate check-in, or event/tier has orders) |
| `429` | Too Many Requests (`@nestjs/throttler` rate limit exceeded) |
| `501` | Not Implemented (`KHQR` provider stub without live credentials) |
| `503` | Service Unavailable (`/health` database check failed) |

---

## 11. Security Rules Enforced

- Global `ValidationPipe` with `whitelist: true` and `forbidNonWhitelisted: true`.
- Server-side pricing in integer minor units (`money.util.ts`) — client totals are ignored.
- Rate limits applied globally (200 req/min) and strictly on auth, payment, and ticket validation endpoints.
- Sensitive hashes (`password`, `qrTokenHash`, `guestTokenHash`) are stripped from all API responses.

For full JSON request/response examples, see [`docs/api-contracts.md`](https://github.com/E-Ticket-Team/E-Ticket/blob/main/docs/api-contracts.md).
