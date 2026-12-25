# Development Guide

## 1. Overview

This guide describes the planned local development workflow for MaxwellVPN.

## 2. Technology Stack

| Component | Technology |
|---|---|
| Backend | Python |
| API Framework | FastAPI |
| Frontend | React |
| Telegram Bot | Python |
| Telegram Mini App | React |
| Database | PostgreSQL |
| VPN | WireGuard |
| Infrastructure | Docker |
| Operating System | Debian |

Versions and exact dependencies will be pinned in project configuration files.

## 3. Repository Structure

```text
MaxwellVPN/
├── backend/
│   ├── app/
│   ├── tests/
│   └── requirements.txt
├── frontend/
├── telegram-bot/
├── telegram-mini-app/
├── vpn-manager/
├── database/
│   └── migrations/
├── infrastructure/
├── docs/
├── tests/
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

## 4. Development Principles

- Keep application components modular.
- Separate business logic from API routes.
- Use environment variables for configuration.
- Never commit secrets.
- Write tests for important business logic.
- Document API changes.
- Use database migrations for schema changes.
- Keep VPN infrastructure operations separate from public API routes.

## 5. Local Environment

Recommended development tools:

- Python.
- Node.js.
- Git.
- Docker.
- PostgreSQL.
- An IDE such as Visual Studio Code.

The exact required versions will be specified as the project develops.

## 6. Backend Structure

The backend should be organized into independent modules:

```text
backend/
└── app/
    ├── main.py
    ├── api/
    ├── core/
    ├── models/
    ├── schemas/
    ├── services/
    ├── database/
    └── tests/
```

Responsibilities:

- `api/` — HTTP endpoints.
- `core/` — configuration and security.
- `models/` — database models.
- `schemas/` — request and response validation.
- `services/` — business logic.
- `database/` — database connections and migrations.

## 7. Code Quality

The project should gradually introduce:

- Automated tests.
- Formatting.
- Static analysis.
- Dependency pinning.
- Continuous integration.

## 8. Development Environments

Keep development and production environments separate.

Development credentials and test data must never be reused as production credentials.

## 9. Pull Requests

Before submitting a pull request:

1. Describe the change.
2. Explain which components are affected.
3. Run relevant tests.
4. Check that no secrets are included.
5. Update documentation if necessary.

## 10. Project Status

This guide describes the intended development workflow. Some directories and tools may not exist yet.
