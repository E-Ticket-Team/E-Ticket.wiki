# Authentication and Permissions

## 1. Overview

This document explains how authentication, guest checkout authorization, and role-based access control (RBAC) work in the **Universal E-Ticketing Platform**.

The platform defines four database roles (`Role` enum) plus unauthenticated guest checkout:

- `CUSTOMER`
- `ORGANIZER`
- `SCANNER` (gate staff)
- `ADMIN`
- *(Guest buyer via per-order `guestToken`)*

All permissions are enforced on the NestJS backend via `JwtAuthGuard`, `OptionalJwtAuthGuard`, `RolesGuard`, and service-level ownership checks.

---

## 2. Registration, Login & Google OAuth 2.0

### Public Registration
- `POST /api/v1/auth/register/customer` creates a `CUSTOMER` account.
- `POST /api/v1/auth/register/organization` creates an `ORGANIZER` account (`organizationName` required).
- `POST /api/v1/auth/register` accepts `PublicRegistrationRole` (`CUSTOMER` or `ORGANIZER` only) — **`ADMIN` and `SCANNER` cannot be self-assigned**.
- Emails are trimmed and normalized to lowercase; passwords (minimum 6 characters on public registration, minimum 8 for admin/team provisioning) are hashed using `bcryptjs` (`10` salt rounds).

### Email/Password & Google Sign-In
- `POST /api/v1/auth/login` verifies credentials and rejects suspended users (`isActive === false`) or passwordless Google-only accounts (`password === null`).
- `GET /api/v1/auth/google/config` exposes `{ enabled, clientId }` (public OAuth Web Client ID only).
- `POST /api/v1/auth/google` verifies a Google Identity Services `credential` (ID token via `OAuth2Client.verifyIdToken`) or `accessToken` (via Google `userinfo` endpoint), links or creates a `CUSTOMER`/`ORGANIZER` account, and issues platform session credentials.
- `POST /api/v1/auth/logout` clears the `HttpOnly` cookie.

---

## 3. Session & Token Transport

- **Dual JWT Extraction (`JwtStrategy`):** Accepts tokens from either:
  1. `HttpOnly` cookie `eticket_access_token` (`sameSite: 'lax'`, `secure: COOKIE_SECURE`, `path: '/'`), or
  2. `Authorization: Bearer <accessToken>` header.
- **Active Account Check:** On every authenticated request, `JwtStrategy.validate()` loads the user from PostgreSQL and rejects requests if the user does not exist or `isActive === false`.
- **Guest Order Access (`OrdersService.assertOrderAccess`):** Guest buyers receive a one-time 32-byte hex `guestToken` upon `POST /api/v1/orders`; only its SHA-256 `guestTokenHash` is stored in PostgreSQL and verified with `crypto.timingSafeEqual` via `x-guest-token` or `?token=`.

---

## 4. User Roles

### `CUSTOMER`
- Browse published events and view ticket tier availability.
- Reserve and purchase tickets, cancel `PENDING` orders, or refund unused `PAID` orders.
- View personal orders (`/my-account`) and digital QR boarding passes (`/my-tickets`).
- Inspect own tickets via `GET /api/v1/tickets/:code`.

### `ORGANIZER`
- Create and manage own events (`DRAFT`, `PUBLISHED`, `CANCELLED`, `COMPLETED`) and ticket tiers.
- View gross/refunded/net revenue analytics, buyers list, attendees, and check-in logs for own events.
- Provision and assign `SCANNER` gate staff across selected or all created events (`POST /api/v1/organizer/team` and `/events/:eventId/scanners`).
- Validate QR tickets at the gate **only for events they created**.

### `SCANNER`
- View only events explicitly assigned via `EventScanner` (`GET /api/v1/tickets/scanner/events`).
- Validate and check in tickets at `/scanner` (`POST /api/v1/tickets/validate`) for assigned events.
- Cannot purchase tickets, modify events, or access organizer/admin analytics.

### `ADMIN`
- Full platform access across `/admin` and all endpoints:
  - View platform-wide overview KPIs and 14-day sales series.
  - Create users with any role (`POST /api/v1/admin/users`) and update roles or `isActive` status (`PATCH /api/v1/admin/users/:id`).
  - Self-protection rule: an admin cannot suspend or demote their own account.
  - Moderate all events and monitor all orders and issued tickets.

---

## 5. Permission Matrix

| Action | Guest | `CUSTOMER` | `ORGANIZER` | `SCANNER` | `ADMIN` |
|---|---|---|---|---|---|
| Browse `PUBLISHED` events | Yes | Yes | Yes | Yes | Yes |
| Reserve & pay for tickets | Yes (with `guestToken`) | Yes | Yes | No | Yes |
| View own orders & QR passes | Order via `guestToken` | Yes | Yes | No | Yes |
| Create / edit / delete events & tiers | No | No | Own events | No | All events |
| View event revenue, buyers & attendees | No | No | Own events | No | All events |
| Provision / assign `SCANNER` staff | No | No | Own events | No | All events |
| Validate QR tickets (`POST /tickets/validate`) | No | No | Own events | Assigned events | All events |
| Manage platform users, roles & suspension | No | No | No | No | Yes |

---

## 6. Security Rules & Rate Limiting

- Rate limits (`@nestjs/throttler`): 200 req/min global default; 10 req/min on registration; 15 req/min on login & Google auth; 20 req/min on payment confirmation; 60 req/min on ticket validation.
- Secrets (`JWT_SECRET`, `QR_SIGNING_SECRET`) are loaded via environment variables and never exposed to the browser.
- `GOOGLE_CLIENT_ID` / `VITE_GOOGLE_CLIENT_ID` is the only Google config shared with the frontend (public OAuth Client ID; no client secret is stored in frontend code).

---

## 7. Status

**Status:** Implemented and enforced across all NestJS controllers and React `ProtectedRoute` guards on `main`.
