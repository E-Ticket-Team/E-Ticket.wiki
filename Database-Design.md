# Database Design

## Initial Entities
- Users: account details and status.
- Roles: customer, organizer, staff, and admin permissions.
- Events: event information, venue, dates, and organizer.
- Ticket Types: ticket price, capacity, and availability.
- Orders: customer purchases and order status.
- Order Items: ticket types and quantities in each order.
- Payments: provider reference and verified payment status.
- Tickets: unique ticket identifier, QR reference, and usage status.

## Important Rules
- Store monetary values using an appropriate exact numeric type.
- Prevent inventory from being oversold during concurrent purchases.
- Use unique ticket identifiers and enforce single-use validation.
- Never store payment secrets in the database documentation.

## Status
This is an initial outline. Final schema and migrations must be reviewed by the backend team.