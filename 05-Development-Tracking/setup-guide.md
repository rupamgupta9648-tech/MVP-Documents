# Setup Guide

## 1. Purpose

This document explains how to set up the Customer Enquiry Manager project in a local development environment.

It provides instructions for developers and team members to prepare their systems, configure the project, and run the application locally.

## 2. Prerequisites

Before starting, make sure you have the following tools installed:

| Tool | Purpose |
|---|---|
| VS Code / Antigravity | Code editor |
| Git | Version control |
| GitHub | Source code collaboration |
| Node.js | Backend/frontend runtime, if selected |
| npm | Package management, if using Node.js |

**Note:** Final software versions and additional dependencies must follow the approved technical stack.

## 3. Clone the Repository

Open your terminal and navigate to the folder where you want to store the project.

Clone the GitHub repository:

```bash
git clone <GITHUB_REPOSITORY_URL>
```

Navigate into the project folder:

```bash
cd <PROJECT_FOLDER>
```

## 4. Open the Project

Open the project in your preferred code editor.

For VS Code:

```bash
code .
```

Alternatively, open the project folder directly in Antigravity.

## 5. Install Dependencies

Install the dependencies according to the selected technology stack.

If the project uses Node.js and npm:

```bash
npm install
```

This installs the packages listed in `package.json`.

## 6. Environment Configuration

Create a local environment file using the project's environment example.

If `.env.example` exists:

```bash
cp .env.example .env
```

Add the required configuration values to `.env`.

These may include:

- Database connection details
- Authentication configuration
- Backend API configuration
- External API credentials
- Third-party integration settings

**Important:**
- Never share your `.env` file publicly.
- Never commit secret keys to GitHub.
- Keep `.env.example` free of real credentials.

## 7. Database Setup

Once the database technology is finalized:

1. Configure the local database connection.
2. Create the development database.
3. Apply the approved database schema or migrations.
4. Verify database connectivity.
5. Check whether data can be stored and retrieved.

Refer to `03-Technical-Planning/database-schema.md`.

## 8. Run the Application

Use the development command specified in the project's `package.json` or approved framework configuration.

For an npm-based project, the command may be:

```bash
npm run dev
```

The actual command must be verified against the project's configuration.

## 9. Verify Local Setup

After starting the application, verify:

- [ ] Application starts without errors.
- [ ] Frontend loads successfully.
- [ ] Backend server starts successfully.
- [ ] Database connection works.
- [ ] API endpoints respond correctly.
- [ ] Environment variables are loaded.
- [ ] No missing dependency errors appear.

## 10. Git Workflow

Before making changes, synchronize your local branch:

```bash
git pull origin main
```

Check the current Git status:

```bash
git status
```

After making changes:

```bash
git add .
git commit -m "describe your changes"
git push origin main
```

**Important:** Follow the team's agreed branch and pull-request workflow. Do not push directly to `main` if the team requires pull requests.

## 11. Troubleshooting

| Problem | Possible Solution |
|---|---|
| Dependencies missing | Run `npm install` |
| Application won't start | Check terminal errors |
| Database connection failed | Verify database credentials |
| Environment variables missing | Check `.env` configuration |
| Git synchronization issue | Check branch and remote status |
| API request failed | Verify backend URL and server status |

## 12. Important Project References

Before starting development, review these project documents:

| Document | Purpose |
|---|---|
| `product-overview.md` | Understand the product |
| `mvp-scope.md` | Understand MVP features |
| `user-flow.md` | Understand user journeys |
| `feature-prioritization.md` | Understand feature priorities |
| `architecture.md` | Understand system architecture |
| `database-schema.md` | Understand database structure |
| `api-contracts.md` | Understand API specifications |
| `tech-stack.md` | Understand selected technologies |

## 13. Setup Completion Checklist

- [ ] Repository cloned successfully.
- [ ] Project opened in the code editor.
- [ ] Required tools installed.
- [ ] Dependencies installed.
- [ ] Environment variables configured.
- [ ] Database configured.
- [ ] Application runs locally.
- [ ] Basic functionality verified.

## 14. Documentation Maintenance

This guide must be updated as the project develops.

The development team must ensure:

- Commands match the actual project configuration.
- Required dependencies are documented.
- Environment variables are documented.
- Database setup instructions are accurate.
- Troubleshooting solutions are based on tested issues.

**Important:** Do not mark setup as complete until the application has been successfully started and verified on a local machine.