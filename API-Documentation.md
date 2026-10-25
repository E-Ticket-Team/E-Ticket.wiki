# API Documentation

## 1. Overview

This document defines the proposed REST API for the E-Ticket Universal Ticketing Platform.

**Base URL (development):** `http://localhost:3000/api/v1`

**Format:** JSON

**Status:** Proposed specification. Endpoints will become available as the backend is implemented.

## 2. Authentication

Protected endpoints require a valid authentication token.

Example header:

`Authorization: Bearer <access_token>`

Public endpoints do not require authentication. The backend must verify user identity and permissions on every protected request.

## 3. Authentication Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Register a customer |
| POST | `/auth/login` | Sign in |
| POST | `/auth/refresh` | Refresh an access token |
| POST | `/auth/logout` | Sign out |
| GET | `/auth/me` | Get current user profile |

## 4. Event Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/events` | List published events |
| GET | `/events/:id` | Get event details |
| POST | `/events` | Create an event (organizer) |
| PATCH | `/events/:id` | Update an authorized event |
| DELETE | `/events/:id` | Archive or remove an authorized event |

## 5. Ticket Type Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/events/:eventId/ticket-types` | List ticket types |
| POST | `/events/:eventId/ticket-types` | Create a ticket type |
| PATCH | `/ticket-types/:id` | Update ticket type |
| DELETE | `/ticket-types/:id` | Disable a ticket type |

## 6. Order and Payment Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/orders` | Create an order |
| GET | `/orders/:id` | Get an authorized order |
| GET | `/orders` | List the current user's orders |
| POST | `/payments` | Start a payment |
| GET | `/payments/:id` | Check payment status |
| POST | `/payments/webhook` | Receive verified provider notifications |

The backend must verify payment status with the payment provider or a trusted server-side verification process. Never issue a valid ticket solely because the browser reports successful payment.

## 7. Ticket Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/tickets/:id` | Get an authorized ticket |
| GET | `/tickets/my-tickets` | List the current user's tickets |
| POST | `/tickets/:id/validate` | Validate a ticket (authorized staff) |

Ticket validation must be atomic so that two scanners cannot successfully redeem the same ticket at the same time.

## 8. Organizer Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/organizer/events` | List the organizer's events |
| GET | `/organizer/events/:id/orders` | View event orders |
| GET | `/organizer/events/:id/statistics` | View event statistics |

Organizers may access only events they own or have been authorized to manage.

## 9. Admin Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/admin/users` | Manage user accounts |
| GET | `/admin/events` | Review events |
| PATCH | `/admin/events/:id/status` | Change event status |
| GET | `/admin/audit-logs` | Review administrative audit logs |

All admin routes require administrator permissions and must be recorded where appropriate.

## 10. Standard Error Responses

| Status | Meaning |
|---|---|
| 400 | Invalid request |
| 401 | Not authenticated |
| 403 | Permission denied |
| 404 | Resource not found |
| 409 | Conflict, such as a ticket already used |
| 422 | Validation failed |
| 429 | Too many requests |
| 500 | Unexpected server error |

Error responses should use a consistent JSON structure and must not expose secrets or internal stack traces.

## 11. API Security Rules

- Validate all request parameters and request bodies.
- Enforce role-based permissions on the server.
- Never expose passwords, private payment data, or secret keys.
- Use database transactions for order creation, inventory reservation, payment confirmation, and ticket redemption.
- Verify payment webhooks using the payment provider's official verification method.
- Prevent duplicate payment processing and duplicate ticket redemption.
- Apply rate limits to login, payment, and ticket validation endpoints.
- Document any endpoint changes before release.

## 12. Implementation Notes

These endpoints are the initial API proposal. The backend team may refine names and request schemas during implementation, but changes must be documented and coordinated with the frontend team.