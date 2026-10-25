# System Architecture

## 1. Overview

The Universal E-Ticketing Platform uses a client-server architecture.

The frontend provides the user interface. The backend handles business logic, authentication, ticket inventory, orders, payments, and QR validation. PostgreSQL stores persistent application data.

## 2. Technology Stack

- Frontend: React + TypeScript
- Backend: NestJS + TypeScript
- Database: PostgreSQL
- Optional cache: Redis
- Deployment: Docker + Nginx + HTTPS
- Version control: GitHub

## 3. Architecture Diagram

```text
Customers / Organizers / Staff / Admin
                  |
                  v
        React + TypeScript
             Frontend
                  |
             HTTPS / REST
                  |
                  v
        NestJS REST API
                  |
       +----------+-----------+
       |          |           |
       v          v           v
 Authentication  Events    Orders/Tickets
       |          |           |
       +----------+-----------+
                  |
                  v
              PostgreSQL
                  |
                  v
       Verified Payment Provider

Staff Scanner ---> NestJS Ticket Validation
```

This is the planned logical architecture. The actual deployment topology may change during implementation.

## 4. Frontend Responsibilities

The frontend provides:

- Registration and login screens
- Event discovery and search
- Event details and ticket selection
- Checkout and order status
- Customer ticket wallet
- Organizer event management
- Staff QR scanning interface
- Administrator dashboard

The frontend must not be trusted to determine whether a payment is successful or whether a ticket is valid.

## 5. Backend Responsibilities

The NestJS API handles:

- Authentication and authorization
- User and role management
- Event and ticket-type management
- Ticket inventory and reservations
- Orders and payment status
- Ticket issuance
- QR ticket validation
- Reporting and audit logs

All sensitive business rules must be enforced on the backend.

## 6. Database Responsibilities

PostgreSQL stores users, roles, events, ticket types, orders, order items, payment records, issued tickets, and audit records.

Database constraints and transactions help prevent inconsistent data, duplicate ticket use, and overselling.

## 7. Payment Integration

1. The customer creates an order.
2. The backend records the pending order and applies an inventory reservation policy.
3. The customer completes payment through the configured provider.
4. The backend verifies payment using a trusted provider API, signed callback, or another supported verification mechanism.
5. The backend updates the order and issues tickets only after confirmed payment.

Payment secrets must remain on the backend.

## 8. QR Ticket Validation

Each issued ticket has a unique, unpredictable identifier or secure token.

When staff scan a ticket:

1. The scanner sends the ticket token to the backend.
2. The backend verifies the token and ticket status.
3. The backend checks that the ticket belongs to the correct event and is valid for entry.
4. The backend atomically marks the ticket as used.
5. The scanner displays the result.

Repeated scans of an already-used ticket must be rejected.

## 9. Security and Reliability

- Enforce role-based authorization for protected endpoints.
- Validate request data on the backend.
- Use HTTPS in deployed environments.
- Store secrets in environment variables or a secret manager.
- Apply rate limits to sensitive endpoints.
- Use database transactions for inventory and ticket validation.
- Record important administrative and ticket-validation actions.
- Back up the database and test recovery procedures.

## 10. Future Improvements

Possible future enhancements include:

- Redis caching and distributed rate limiting
- Seat selection and seating maps
- Mobile applications
- Advanced analytics
- Additional payment providers
- High-availability deployment

## 11. Implementation Status

This page describes the planned architecture. Update it when implementation decisions are finalized and verified.
