# Database Design

## 1. Overview

The **Universal E-Ticketing Platform** uses **PostgreSQL 16** managed through **Prisma ORM 5** (`backend/prisma/schema.prisma`).

All primary keys use **UUID v4** (`@default(uuid())`) and monetary amounts use fixed-precision **`DECIMAL(10, 2)`** paired with integer minor-unit math (`money.util.ts`) to prevent floating-point drift.

---

## 2. Database Entities & Enums

### Enums
- **`Role`**: `ADMIN`, `ORGANIZER`, `CUSTOMER`, `SCANNER`
- **`EventStatus`**: `DRAFT`, `PUBLISHED`, `CANCELLED`, `COMPLETED`
- **`OrderStatus`**: `PENDING`, `PAID`, `CANCELLED`, `REFUNDED`, `EXPIRED`
- **`TicketStatus`**: `VALID`, `USED`, `CANCELLED`
- **`PaymentProvider`**: `MOCK`, `KHQR`
- **`PaymentStatus`**: `PENDING`, `SUCCEEDED`, `FAILED`, `REFUNDED`

### Tables (8 Models)
1. `users` (`User`)
2. `events` (`Event`)
3. `ticket_types` (`TicketType`)
4. `orders` (`Order`)
5. `order_items` (`OrderItem`)
6. `payments` (`Payment`)
7. `tickets` (`Ticket`)
8. `event_scanners` (`EventScanner`)

---

## 3. Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS ||--o{ EVENTS : "organizes (organizerId)"
    USERS ||--o{ ORDERS : "places (userId, optional for guest)"
    USERS ||--o{ EVENT_SCANNERS : "assigned (userId)"
    USERS ||--o{ TICKETS : "checks in (checkedInById)"
    EVENTS ||--o{ TICKET_TYPES : "defines (Cascade)"
    EVENTS ||--o{ EVENT_SCANNERS : "authorizes (Cascade)"
    ORDERS ||--o{ ORDER_ITEMS : "reserves (Cascade)"
    ORDERS ||--o{ PAYMENTS : "settles (Cascade)"
    ORDERS ||--o{ TICKETS : "issues (Cascade)"
    TICKET_TYPES ||--o{ ORDER_ITEMS : "quoted by"
    TICKET_TYPES ||--o{ TICKETS : "grants"
```

---

## 4. Table Specifications

### `users` (`User`)
| Column | Type | Constraints / Default | Notes |
|---|---|---|---|
| `id` | `UUID` | PK, `@default(uuid())` | User ID |
| `email` | `TEXT` | `UNIQUE`, `NOT NULL` | Normalized lowercase |
| `password` | `TEXT` | Nullable | Bcrypt hash (nullable for Google OAuth accounts) |
| `googleId` | `TEXT` | `UNIQUE`, Nullable | Google `sub` identifier |
| `avatarUrl` | `TEXT` | Nullable | Profile picture URL from Google |
| `firstName`, `lastName` | `TEXT` | Nullable | Display name |
| `organizationName` | `TEXT` | Nullable | Organization name for `ORGANIZER` accounts |
| `phoneNumber` | `TEXT` | Nullable | Contact phone |
| `role` | `Role` | `@default(CUSTOMER)` | `ADMIN`, `ORGANIZER`, `CUSTOMER`, `SCANNER` |
| `isActive` | `BOOLEAN` | `@default(true)` | Soft account suspension toggle |
| `createdAt`, `updatedAt` | `TIMESTAMP` | Auto-managed | Audit timestamps |

### `events` (`Event`)
| Column | Type | Constraints / Default | Notes |
|---|---|---|---|
| `id` | `UUID` | PK | Event ID |
| `title` | `TEXT` | `NOT NULL` | Event title |
| `description` | `TEXT` | Nullable | Description |
| `category` | `TEXT` | Nullable | Indexed category label |
| `venue` | `TEXT` | `NOT NULL` | Venue name |
| `location` | `TEXT` | Nullable | City / country |
| `bannerUrl` | `TEXT` | Nullable | Local `/banners/*.jpg` or external URL |
| `startDate`, `endDate` | `TIMESTAMP` | `NOT NULL` | `endDate` must be after `startDate` |
| `status` | `EventStatus` | `@default(DRAFT)` | `DRAFT`, `PUBLISHED`, `CANCELLED`, `COMPLETED` |
| `organizerId` | `UUID` | FK -> `users.id` | Owning organizer |

Indexes: `[status, startDate]`, `[organizerId]`, `[category]`.

### `ticket_types` (`TicketType`)
| Column | Type | Constraints / Default | Notes |
|---|---|---|---|
| `id` | `UUID` | PK | Tier ID |
| `eventId` | `UUID` | FK -> `events.id` (`CASCADE`) | Parent event |
| `name`, `description` | `TEXT` | `name` `NOT NULL` | Tier name & perks |
| `price` | `DECIMAL(10,2)` | `NOT NULL` | Price in USD (`>= 0`) |
| `totalQuantity` | `INT` | `NOT NULL` | Total allocated capacity |
| `remainingQuantity` | `INT` | `NOT NULL` | Unreserved, unsold capacity |

### `orders` (`Order`)
| Column | Type | Constraints / Default | Notes |
|---|---|---|---|
| `id` | `UUID` | PK | Order ID |
| `userId` | `UUID` | FK -> `users.id`, Nullable | Null for guest checkout orders |
| `guestName`, `guestEmail`, `guestPhone` | `TEXT` | Nullable | Populated for guest orders |
| `guestTokenHash` | `TEXT` | Nullable | SHA-256 hash of guest order token |
| `totalAmount` | `DECIMAL(10,2)` | `NOT NULL` | Computed server-side from `OrderItem` subtotals |
| `currency` | `TEXT` | `@default("USD")` | Currency code |
| `status` | `OrderStatus` | `@default(PENDING)` | `PENDING`, `PAID`, `CANCELLED`, `REFUNDED`, `EXPIRED` |
| `paymentReference` | `TEXT` | Nullable | Provider settlement reference |
| `expiresAt`, `paidAt`, `cancelledAt` | `TIMESTAMP` | Nullable | Lifecycle timestamps |
| `cancellationReason` | `TEXT` | Nullable | Optional cancel/refund reason |
| `inventoryReleased` | `BOOLEAN` | `@default(false)` | Single-release guard preventing double inventory return |

Indexes: `[userId, createdAt]`, `[status, expiresAt]`.

### `order_items` (`OrderItem`)
Snapshots `ticketTypeId`, `quantity`, `unitPrice` (`DECIMAL(10,2)`), and `subtotal` (`DECIMAL(10,2)`) at reservation time so later tier price edits never alter historical orders. Cascades on `Order` deletion.

### `payments` (`Payment`)
Stores `orderId` (FK `CASCADE`), `provider` (`MOCK` | `KHQR`), `amount` (`DECIMAL(10,2)`), `currency`, `status` (`PENDING` | `SUCCEEDED` | `FAILED` | `REFUNDED`), unique `idempotencyKey`, unique `providerReference`, `failureReason`, `metadata` (`Json`), and `paidAt`.

### `tickets` (`Ticket`)
| Column | Type | Constraints / Default | Notes |
|---|---|---|---|
| `id` | `UUID` | PK | Ticket ID |
| `orderId` | `UUID` | FK -> `orders.id` (`CASCADE`) | Parent order |
| `ticketTypeId` | `UUID` | FK -> `ticket_types.id` | Ticket tier |
| `ticketCode` | `TEXT` | `UNIQUE`, `NOT NULL` | Non-sequential `TKT-XXXXXX-XXXXXX` code |
| `qrCode` | `TEXT` | Nullable | Optional legacy field |
| `qrTokenHash` | `TEXT` | `UNIQUE`, Nullable | SHA-256 digest of `ETK1.<ticketCode>.<sig>` (raw credential is never stored) |
| `status` | `TicketStatus` | `@default(VALID)` | `VALID`, `USED`, `CANCELLED` |
| `usedAt` | `TIMESTAMP` | Nullable | Gate check-in timestamp |
| `checkedInById` | `UUID` | FK -> `users.id` (`SetNull`), Nullable | Staff/organizer/admin who validated entry |

### `event_scanners` (`EventScanner`)
Maps authorized `SCANNER` users to specific `Event` records (`@@unique([eventId, userId])`), cascading when either the event or user is deleted.

---

## 5. Inventory & Concurrency Rules

- `TicketType.remainingQuantity` tracks unreserved, unsold capacity.
- Order creation runs inside a `Serializable` transaction (with up to 3 `P2034` serialization retries) and decrements `remainingQuantity` conditionally (`where: { id, remainingQuantity: { gte: quantity } }`).
- Cancelling or expiring a `PENDING` order or refunding an unused `PAID` order claims the order conditionally (`where: { id, status, inventoryReleased: false }`) before incrementing `remainingQuantity`, guaranteeing inventory is never released twice.
- Ticket check-in uses `tx.ticket.updateMany({ where: { id, status: 'VALID' }, data: { status: 'USED', usedAt, checkedInById } })` so concurrent scans cannot both succeed.

---

## 6. Versioned Migrations & Seed Data

Migrations live under `backend/prisma/migrations/`:
1. `20261121154357_upgrade_ticketing_lifecycle` — Full ticketing lifecycle, `OrderItem`, `Payment`, `EventScanner`, `qrTokenHash`, `checkedInById`, and indexes.
2. `20261121170000_add_google_oauth` — Nullable `password`, `googleId`, `avatarUrl`.
3. `20261121180000_add_guest_checkout_orders` — Nullable `Order.userId`, `guestName`, `guestEmail`, `guestPhone`, `guestTokenHash`.

Docker container startup (`backend/docker-entrypoint.sh`) automatically runs `npx prisma migrate deploy` when `prisma/migrations/` is present. `npm run prisma:seed` populates 4 demo users, 6 published events with 12 ticket tiers, scanner assignments, and 1 paid order with ticket `TKT-2026-VIP-001`.

---

## 7. Status

**Status:** Implemented and deployed via Prisma migrations on `main`.
