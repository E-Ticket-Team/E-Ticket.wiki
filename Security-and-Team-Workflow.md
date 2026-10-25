# Security and Team Workflow

## Security Rules
- Never commit passwords, tokens, private keys, or production .env files.
- Validate all input on the backend.
- Enforce role-based access control.
- Verify payment status using trusted provider mechanisms.
- Make QR ticket validation atomic to prevent duplicate entry.
- Keep personal information protected.

## Team Workflow
1. Create or select a GitHub Issue.
2. Create a branch for the task.
3. Make and test the changes.
4. Open a Pull Request.
5. Request review and resolve feedback.
6. Merge after required checks pass.

## Definition of Done
Code is reviewed, relevant tests pass, documentation is updated, and no secrets are committed.