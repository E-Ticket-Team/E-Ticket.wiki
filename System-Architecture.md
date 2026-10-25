# System Architecture

## Overview
The React frontend communicates with the NestJS REST API over HTTPS. The API validates requests and accesses PostgreSQL.

## Main Components
1. Frontend: pages, forms, event browsing, checkout, and organizer dashboard.
2. Backend: authentication, events, orders, payments, tickets, and administration.
3. PostgreSQL: persistent application data.
4. Payment provider: processes payment and provides trusted payment status verification.
5. QR validation: checks ticket authenticity and whether it has already been used.

## Purchase Flow
1. Customer selects tickets.
2. Backend creates an order and reserves available inventory safely.
3. Customer completes payment.
4. Backend verifies payment with the provider.
5. Backend issues unique tickets with QR codes only after verified payment.
6. Staff scan a QR code; the backend atomically marks a valid ticket as used.

## Security
Never trust payment status supplied only by the browser. Protect API routes with authentication and role-based authorization.