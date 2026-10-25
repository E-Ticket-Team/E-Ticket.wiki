# Setup Guide

This guide explains how to prepare a development environment for the Universal E-Ticketing Platform.

## 1. Required Software

Install the following tools:

- **Git:** Version control and collaboration.
- **Node.js LTS:** Runtime for the frontend and backend.
- **npm:** Package manager included with Node.js.
- **Visual Studio Code:** Recommended code editor.
- **PostgreSQL:** Relational database.
- **Docker Desktop:** Optional container environment for local development.

Verify Git and Node.js installations by running these commands in PowerShell:

```powershell
git --version
node --version
npm --version
```

If a command is not recognized, check that the software is installed and its executable directory is in PATH.

## 2. Planned Repository Structure

```text
E-Ticket/
├── frontend/
├── backend/
├── docs/
├── infra/
├── .gitignore
├── .env.example
├── docker-compose.yml
└── README.md
```

This is the planned structure. Create the directories as the project implementation begins.

## 3. Frontend Setup

The frontend will use React and TypeScript.

After the `frontend/` application has been initialized, navigate into that directory, install its dependencies, and use the development command defined in its `package.json`.

The exact commands will be documented after the project is created.

## 4. Backend Setup

The backend will use NestJS and TypeScript.

After the `backend/` application has been initialized, install its dependencies and configure the required environment variables.

The backend must connect to PostgreSQL using a secure configuration.

## 5. Database Setup

Create a development PostgreSQL database for the application.

Keep database credentials in a local environment file that is excluded from Git.

Database schema changes should be managed through migrations rather than manual production database edits.

## 6. Environment Variables

Create local environment files based on `.env.example`.

Possible configuration values include:

- Database connection settings
- Application port
- Authentication secret
- Payment provider configuration

Use placeholders in `.env.example`. Never commit real passwords, authentication secrets, payment credentials, or production `.env` files.

## 7. Running the Application

The exact startup instructions will be added once the frontend, backend, and database configurations exist.

Each component should have its own documented development and test commands.

## 8. Troubleshooting

- If Node.js commands fail, verify the installation and restart PowerShell.
- If the database connection fails, check PostgreSQL is running and verify the local connection settings.
- If a port is already in use, configure an available development port.
- If dependencies fail to install, check the Node.js version and the package manager output.

## 9. Setup Completion Checklist

- [ ] Git is installed.
- [ ] Node.js LTS and npm are installed.
- [ ] Visual Studio Code is installed.
- [ ] PostgreSQL is available.
- [ ] Repository structure is created.
- [ ] Environment variables are configured locally.
- [ ] Frontend and backend can start successfully.
- [ ] Setup instructions have been verified by another team member.

## 10. Maintenance

Update this guide whenever the team changes dependencies, setup commands, environment variables, or development workflows.
