# Database Design

## 1. Overview

The Universal E-Ticketing Platform uses PostgreSQL as its primary relational database.

The database must maintain data integrity, protect customer information, track payments, and prevent ticket overselling or duplicate entry.

The schema described here is the initial design. The backend team must review it before implementation.

## 2. Database Entities

The initial database contains these entities:

1. Users
2. Roles and User Roles
3. Events
4. Venues
5. Ticket Types
6. Orders
7. Order Items
8. Payments
9. Tickets
10. Ticket Scan Logs
11. Audit Logs

## 3. Entity Relationships

- A user can have multiple roles.
- An organizer can create multiple events.
- An event can have multiple ticket types.
- A customer can create multiple orders.
- An order can contain multiple order items.
- An order can have multiple payment attempts.
- An order item can result in multiple issued tickets.
- Each ticket belongs to one event and one ticket type.
- A ticket can have multiple scan attempts recorded in the scan logs.

## 4. Users

Suggested fields:

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR | Display name |
| email | VARCHAR | Unique account email |
| password_hash | VARCHAR | Hashed password |
| status | VARCHAR | Account status |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update time |

Requirements:

- Email must be unique.
- Store password hashes, never plaintext passwords.
- Validate account status before allowing protected actions.
- Apply appropriate protection to personal information.

## 5. Roles and User Roles

### Roles

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR | Role name |

Initial roles include `customer`, `organizer`, `staff`, and `admin`.

### User Roles

| Field | Type | Purpose |
|---|---|---|
| user_id | UUID | References Users |
| role_id | UUID | References Roles |

Use a composite unique constraint or primary key on `(user_id, role_id)` to prevent duplicate role assignments.

## 6. Venues

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR | Venue name |
| address | TEXT | Venue address |
| capacity | INTEGER | Maximum venue capacity |
| created_at | TIMESTAMPTZ | Creation time |

Capacity must be positive when specified. More detailed seating and seat-map entities can be added later.

## 7. Events

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| organizer_id | UUID | References Users |
| venue_id | UUID | References Venues, nullable if not applicable |
| title | VARCHAR | Event title |
| description | TEXT | Event details |
| starts_at | TIMESTAMPTZ | Start time |
| ends_at | TIMESTAMPTZ | End time |
| status | VARCHAR | Draft, published, cancelled, or completed |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update time |

Requirements:

- The end time must be after the start time.
- Only authorized organizers can manage their events.
- Validate event status transitions on the backend.

## 8. Ticket Types

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| event_id | UUID | References Events |
| name | VARCHAR | Ticket category |
| price | NUMERIC(12,2) | Ticket price |
| currency | CHAR(3) | Currency code |
| total_quantity | INTEGER | Total ticket inventory |
| sold_quantity | INTEGER | Confirmed sold quantity |
| sales_start_at | TIMESTAMPTZ | Sales start time |
| sales_end_at | TIMESTAMPTZ | Sales end time |

Requirements:

- Price cannot be negative.
- Inventory quantities cannot be negative.
- Sold quantity cannot exceed total quantity.
- Enforce inventory rules using transactions and appropriate locking or atomic updates.
- Store money using an exact numeric type, not floating-point values.

## 9. Orders

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| customer_id | UUID | References Users |
| order_number | VARCHAR | Unique public order reference |
| status | VARCHAR | Pending, confirmed, expired, cancelled, or refunded |
| subtotal | NUMERIC(12,2) | Item total |
| fees | NUMERIC(12,2) | Applicable fees |
| total_amount | NUMERIC(12,2) | Amount payable |
| currency | CHAR(3) | Currency code |
| expires_at | TIMESTAMPTZ | Reservation or checkout expiry |
| created_at | TIMESTAMPTZ | Creation time |

The backend must calculate all prices. Never trust totals submitted by the frontend.

## 10. Order Items

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| order_id | UUID | References Orders |
| ticket_type_id | UUID | References Ticket Types |
| quantity | INTEGER | Number of tickets |
| unit_price | NUMERIC(12,2) | Price captured at purchase time |
| line_total | NUMERIC(12,2) | Total for the item |

Store the agreed purchase price so future ticket-price changes do not change historical orders.

## 11. Payments

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| order_id | UUID | References Orders |
| provider | VARCHAR | Payment provider |
| provider_reference | VARCHAR | Provider transaction reference |
| amount | NUMERIC(12,2) | Payment amount |
| currency | CHAR(3) | Currency code |
| status | VARCHAR | Pending, succeeded, failed, or refunded |
| verified_at | TIMESTAMPTZ | Verification time |
| created_at | TIMESTAMPTZ | Creation time |

Requirements:

- Use a unique constraint for provider transaction identifiers where appropriate.
- Verify payment using a trusted provider mechanism.
- Make payment processing idempotent so repeated callbacks do not issue duplicate tickets.
- Never store secret payment credentials in this table.
- Keep a reliable record of payment status changes.

## 12. Tickets

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| order_item_id | UUID | References Order Items |
| event_id | UUID | References Events |
| ticket_type_id | UUID | References Ticket Types |
| public_code | VARCHAR | Unique ticket reference |
| token_hash | VARCHAR | Hash of the secure QR token, if applicable |
| status | VARCHAR | Valid, used, cancelled, or refunded |
| issued_at | TIMESTAMPTZ | Issue time |
| used_at | TIMESTAMPTZ | Entry validation time, nullable |

Requirements:

- Each issued ticket must have a unique identifier.
- QR codes must not expose personal information or predictable sequential IDs.
- Issue tickets only after the required payment conditions are verified.
- Ticket validation must atomically check and update the ticket status.
- Only authorized staff can validate tickets for the relevant event.

## 13. Ticket Scan Logs

Suggested fields:

- `id`: UUID primary key
- `ticket_id`: reference to Tickets, nullable for invalid unknown tokens
- `event_id`: reference to Events, when known
- `staff_user_id`: reference to Users, when known
- `result`: accepted, already used, invalid, cancelled, or wrong event
- `scanned_at`: timestamp
- `request_id`: optional request or correlation reference

Store only the information needed for security and auditing. Avoid storing raw QR tokens in logs.

## 14. Audit Logs

Audit logs record important administrative and security-sensitive actions.

Suggested fields:

- `id`: UUID primary key
- `actor_user_id`: nullable reference to Users
- `action`: action name
- `entity_type`: affected entity type
- `entity_id`: affected entity identifier
- `metadata`: limited JSONB details
- `created_at`: timestamp

Do not store passwords, secret tokens, or sensitive payment credentials in audit metadata.

## 15. Data Integrity and Indexes

Recommended database protections:

- Primary keys for all entities.
- Foreign keys for relationships.
- Unique constraints for email, order numbers, ticket references, and applicable provider transaction identifiers.
- Check constraints for prices, quantities, and event dates.
- Indexes for frequently searched events, order ownership, ticket identifiers, and payment references.
- Transactions for inventory reservations, order confirmation, and ticket validation.

Choose indexes based on actual queries and verify them using query plans.

## 16. Migrations

All database schema changes must be managed through version-controlled migrations.

The team should:

1. Create a migration for each schema change.
2. Review the migration before merging.
3. Test migrations against a development database.
4. Plan safe migration and rollback procedures.
5. Never use manual production changes as a substitute for version-controlled migrations.

## 17. Open Design Decisions

Before implementation, the backend team must decide:

- Whether users can have multiple roles.
- How staff are assigned to events.
- Whether venues and seating are required for the MVP.
- How ticket inventory is reserved and released.
- How refunds and chargebacks affect tickets.
- How long payment and order records must be retained.
- Which payment provider and currencies are supported.

## 18. Status

This is the initial database design proposal. Update it to match the approved schema and actual migrations as development progresses.
