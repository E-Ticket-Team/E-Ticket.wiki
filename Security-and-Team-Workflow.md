# Security and Team Workflow

## 1. Overview

This document defines the security requirements, team responsibilities, Git workflow, code review process, and development rules for the E-Ticket Universal Ticketing Platform.

Our goal is to build a secure, reliable, and maintainable ticketing system that protects customer information, prevents ticket fraud, and supports collaboration among all team members.

## 2. Security Requirements

### Authentication

- Users must authenticate before accessing protected features.
- Passwords must be securely hashed and never stored as plaintext.
- Authentication tokens must be handled securely.
- Login endpoints must have appropriate rate limits.

### Authorization and Roles

The platform has four main roles:

- **Customer:** Browse events, purchase tickets, and view personal orders.
- **Organizer:** Create and manage authorized events and view sales.
- **Staff:** Validate tickets for assigned events.
- **Administrator:** Manage users, events, and platform operations.

The backend must enforce permissions for every protected request. Hiding a frontend button is not sufficient security.

### Data Protection

- Use HTTPS in production.
- Validate all user input on the backend.
- Use parameterized database queries or a secure ORM.
- Do not expose passwords, access tokens, private keys, or payment secrets.
- Store secrets in environment variables or an appropriate secrets manager.
- Collect and retain only necessary personal information.
- Do not commit `.env` files or production credentials to GitHub.

### Payment Security

- Verify payments through the payment provider's trusted server-side verification process.
- Never trust screenshots or frontend messages as proof of payment.
- Validate payment amount, currency, order reference, and transaction status.
- Process payment notifications idempotently to prevent duplicate processing.
- Issue valid tickets only after successful payment verification.

### Ticket and QR Security

- Generate a unique, unpredictable validation token for each ticket.
- Do not place sensitive personal information directly in QR codes.
- Validate tickets on the backend.
- Prevent the same ticket from being redeemed more than once.
- Use atomic database operations to prevent simultaneous duplicate scans.
- Record ticket validation results for auditing.

## 3. GitHub Repository Security

All team members must follow these rules:

- Never commit passwords, API keys, access tokens, or payment credentials.
- Use `.gitignore` for local configuration, dependencies, build output, and sensitive files.
- Use environment variable examples such as `.env.example` without real secrets.
- Enable two-factor authentication on GitHub accounts where possible.
- Give repository access only to authorized team members.
- Report accidentally exposed credentials immediately and rotate or revoke them.
- Review dependencies and apply relevant security updates.

## 4. Team Members and Responsibilities

| Team Member | Role | Responsibilities |
|---|---|---|
| SRENG Sophea | Project Manager | Plan tasks, coordinate the team, review progress, and manage releases |
| THA Channthy | Backend Engineer | Implement APIs, authentication, and backend business logic |
| LORN DaVid | Backend Engineer | Implement database integration, orders, payments, and ticket processing |
| NETHNIB Sovannarath | Frontend Developer | Build the user interface and connect it to backend APIs |
| THAI Phanet | QA & DevOps Specialist | Test features, manage deployment configuration, and check reliability |

Team members should communicate blockers early and document important technical decisions.

## 5. Git Branching Workflow

Use the following branch strategy:

- `main` — stable, reviewed code suitable for release.
- `develop` — integrated development work, if the team chooses to use it.
- `feature/...` — new features.
- `fix/...` — bug fixes.
- `hotfix/...` — urgent production fixes.

Example branch names:

- `feature/user-authentication`
- `feature/event-management`
- `feature/ticket-purchase`
- `fix/duplicate-ticket-scan`

Create a branch for each task instead of making unrelated changes directly on `main`.

## 6. Pull Request Workflow

1. Select or create a GitHub Issue describing the task.
2. Assign a responsible team member.
3. Create a feature or fix branch.
4. Implement the change and test it locally.
5. Commit the changes with a clear message.
6. Push the branch to GitHub.
7. Open a Pull Request and link the related Issue.
8. Request review from another team member.
9. Resolve review comments and required checks.
10. Merge the approved changes using the agreed repository rules.

Avoid merging unreviewed changes into `main`.

## 7. Commit Message Guidelines

Write short, meaningful commit messages.

Examples:

- `feat: add user registration`
- `feat: implement event listing`
- `fix: prevent duplicate ticket redemption`
- `docs: update API documentation`
- `test: add payment verification tests`
- `refactor: improve order service`

Each commit should focus on a clear change.

## 8. Issue and Project Board Workflow

Use GitHub Issues to track bugs, features, documentation, and improvements.

Each Issue should include:

- A clear title and description.
- Expected behavior or acceptance criteria.
- An assignee.
- A label, such as `backend`, `frontend`, `testing`, or `documentation`.
- A milestone when applicable.

Suggested Project Board columns:

1. **Backlog** — tasks not yet prioritized.
2. **Todo** — tasks ready to start.
3. **In Progress** — tasks currently being developed.
4. **In Review** — changes awaiting review or testing.
5. **Done** — completed and verified work.

Move tasks across the board as work progresses.

## 9. Testing and Code Quality

Before submitting a Pull Request:

- Test the feature or bug fix locally.
- Validate normal, invalid, and unauthorized requests.
- Add automated tests where practical.
- Check that existing functionality still works.
- Review code for exposed secrets and unsafe input handling.
- Confirm that relevant documentation is updated.

Security-critical features require particular attention, including authentication, payment verification, ticket inventory, and QR validation.

## 10. Incident and Vulnerability Reporting

If a security problem is discovered:

1. Inform the Project Manager and responsible developers.
2. Record the issue privately when public disclosure could expose a vulnerability.
3. Assess the affected features and data.
4. Revoke or rotate exposed credentials immediately.
5. Develop and test a fix.
6. Review logs and investigate possible misuse.
7. Document the resolution without publishing sensitive information.

Do not publish real customer data, credentials, or exploitable security details in public Issues.

## 11. Release Workflow

Before a release:

- Review all changes included in the release.
- Run the required automated and manual tests.
- Confirm that database migrations are safe.
- Verify production environment variables and secret configuration.
- Confirm HTTPS and relevant security settings.
- Prepare rollback or recovery instructions.
- Document the release version and important changes.

Only authorized team members should deploy to production.

## 12. Definition of Done

A task is complete when:

- Its acceptance criteria are met.
- The implementation has been tested.
- Code review is complete where required.
- No known secrets have been committed.
- Relevant documentation is updated.
- The change is merged into the agreed branch.
- The GitHub Issue and Project Board status are updated.

## 13. Team Communication

- Discuss major architecture or database changes before implementing them.
- Keep Issues and Pull Requests updated.
- Report blockers as early as possible.
- Avoid silently changing shared API contracts.
- Document decisions that affect multiple team members.
- Treat teammates respectfully and provide constructive code reviews.

## 14. Status

**Status:** Team workflow and security guidelines.

These guidelines should be reviewed regularly and updated as the project develops.