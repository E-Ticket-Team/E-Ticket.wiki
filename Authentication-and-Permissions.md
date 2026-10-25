# Authentication and Permissions

## 1. Overview

This document explains how users sign in to the E-Ticket platform and how permissions are managed.

The platform has four main roles:

- Customer
- Organizer
- Staff
- Administrator

The backend must enforce permissions. Hiding a button in the frontend is not sufficient security.

## 2. User Registration and Login

Customers can register with the required account information and sign in using their registered credentials.

The authentication system should:

- Validate registration and login input.
- Store passwords using a secure password-hashing algorithm.
- Never store plaintext passwords.
- Return an access token after successful authentication.
- Support secure token expiration and renewal.
- Provide a logout process.
- Apply rate limits to repeated login attempts.

## 3. User Roles

### Customer

Customers can:

- Browse published events.
- View event and ticket information.
- Purchase available tickets.
- View their own orders and tickets.
- View their own account profile.

Customers cannot manage other users' accounts or validate tickets as staff.

### Organizer

Organizers can:

- Create and manage their own events.
- Create and manage ticket types for authorized events.
- View orders and sales statistics for their events.
- Review ticket sales.

Organizers cannot modify events owned by other organizers unless explicitly authorized.

### Staff

Staff can:

- Access events assigned to them.
- Scan and validate tickets for authorized events.
- View the minimum ticket information required for entry operations.

Staff cannot access administrator functions or change payment records.

### Administrator

Administrators can:

- Manage user accounts and roles.
- Review and moderate events.
- Monitor platform activity.
- Review audit logs.
- Perform authorized platform-management tasks.

Administrative actions should be logged.

## 4. Permission Matrix

| Action | Customer | Organizer | Staff | Admin |
|---|---|---|---|---|
| Browse published events | Yes | Yes | Yes | Yes |
| Purchase tickets | Yes | If enabled | If enabled | Yes |
| Manage own events | No | Yes | No | Yes |
| View event sales | No | Own events | No | Yes |
| Validate tickets | No | If authorized | Assigned events | If authorized |
| Manage users and roles | No | No | No | Yes |
| View audit logs | No | No | No | Yes |

The final permissions should be confirmed by the project team before implementation.

## 5. Authorization Rules

- Verify the user's identity on protected requests.
- Check the user's role and resource ownership on the backend.
- Deny access by default when permission is missing.
- Prevent users from changing their own role through ordinary profile updates.
- Check event assignments before allowing staff to validate tickets.
- Restrict users to their own orders and tickets.
- Use a separate, protected process for administrative role changes.

## 6. Token and Session Security

- Use short-lived access tokens.
- Protect refresh tokens and support revocation where applicable.
- Never place secrets in frontend source code.
- Use HTTPS in production.
- Avoid logging passwords, tokens, or sensitive payment information.
- Configure browser token storage carefully to reduce token theft risks.

The implementation team must select and document the actual authentication strategy.

## 7. Account and Role Changes

Role changes must be authorized and validated by the backend.

When an account is disabled or a role is changed, the system should ensure that the updated permissions take effect promptly.

Important security events should be recorded in audit logs.

## 8. Acceptance Criteria

The authentication and permissions system is ready for review when:

- Users can register and sign in successfully.
- Invalid credentials are rejected.
- Protected endpoints reject unauthenticated requests.
- Customers cannot access another customer's private orders.
- Organizers cannot modify unauthorized events.
- Staff cannot validate tickets for unassigned events.
- Only authorized administrators can manage roles.
- Sensitive information is not exposed in responses or logs.

## 9. Status

**Status:** Proposed design — implementation pending.

Any changes to roles or permissions must be reviewed and documented by the project team.