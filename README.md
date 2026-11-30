# Docker User Management System

A containerized **User Registration & Management REST API** built with **FastAPI**, **PostgreSQL 16**, **SQLAlchemy**, **Alembic** and **Docker Compose**, with a **GitHub Actions CI/CD** pipeline that tests, builds and publishes the image to **Docker Hub**.

![FastAPI](https://img.shields.io/badge/FastAPI-0.115.12-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Tests](https://img.shields.io/badge/tests-5%20passed-2ea44f)
[![CI](https://github.com/as3115978-ui/Docker_User_Registration_Using_FastAPI/actions/workflows/main.yml/badge.svg)](https://github.com/as3115978-ui/Docker_User_Registration_Using_FastAPI/actions/workflows/main.yml)
[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-a18n05%2Fuser--management--api-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/a18n05/user-management-api)

**Author:** Anshu Singh

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [API Reference](#api-reference)
- [Testing](#testing)
- [CI/CD Pipeline](#cicd-pipeline)
- [Docker Hub Image](#docker-hub-image)
- [Screenshots](#screenshots)
- [Useful Commands](#useful-commands)
- [Security Notes](#security-notes)

---

## Overview

This project demonstrates the complete lifecycle of a containerized application:

- FastAPI runs in an **application container** and PostgreSQL runs in a **separate database container**.
- Docker Compose creates both containers, a private **bridge network** and a **named volume** for persistence.
- The app waits for the PostgreSQL **health check** before starting, then applies **Alembic migrations**.
- Passwords are hashed with **Argon2** and are never returned by the API.
- The API is fully documented with **Swagger UI** at `/docs` and the raw schema at `/openapi.json`.
- Automated **pytest** tests run against an isolated in-memory SQLite database.
- GitHub Actions runs tests, builds the Docker image, and pushes it to Docker Hub on every push to `main`.

The host machine only needs **Docker** — Python and PostgreSQL are not required locally to run the application.

---

## Architecture

```text
                 Browser / curl / Swagger UI
                            |
                  http://localhost:8000
                            |
                    Docker port mapping
                            |
        +-------------------------------------------+
        |   Docker Compose network: backend         |
        |                                           |
        |   +-------------------+                   |
        |   | app               |   TCP 5432        |
        |   | FastAPI + Uvicorn |----------------+  |
        |   | Python 3.12       |                |  |
        |   | port 8000         |                |  |
        |   +-------------------+                |  |
        |                                        v  |
        |                          +-------------------+
        |                          | db                |
        |                          | PostgreSQL 16     |
        |                          | port 5432         |
        |                          +---------+---------+
        +------------------------------------|------+
                                             |
                                     postgres_data
                                      named volume
```

Inside the `app` container, the database hostname is **`db`** (the Compose service name), not `localhost`.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.12 |
| Web framework | FastAPI 0.115.12 + Uvicorn 0.34.0 |
| Database | PostgreSQL 16 |
| ORM | SQLAlchemy 2.0.38 |
| Migrations | Alembic 1.15.1 |
| Validation | Pydantic 2.10.6 + email-validator |
| Password hashing | pwdlib (Argon2) |
| Testing | pytest 8.3.5 + httpx |
| Containerization | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Registry | Docker Hub |

---

## Project Structure

```text
Docker_User_Registration_Using_FastAPI/
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI app, root and /health endpoints
│   ├── database.py          # Engine, session factory, get_db dependency
│   ├── models.py            # SQLAlchemy User model
│   ├── schemas.py           # Pydantic request/response schemas
│   ├── crud.py              # Database CRUD operations
│   ├── security.py          # Argon2 password hashing
│   └── routers/
│       ├── __init__.py
│       └── users.py         # /users endpoints
├── alembic/
│   ├── env.py
│   └── versions/
│       └── 0001_create_users.py
├── tests/
│   ├── __init__.py
│   └── test_users.py
├── docs/
│   └── complete-docker-project-guide.docx
├── .github/
│   └── workflows/
│       └── main.yml         # Test -> Build -> Push to Docker Hub
├── .dockerignore
├── .env.example
├── .gitignore
├── alembic.ini
├── Anshu_Singh_Anshu_Singh_Docker_Assignment_Screenshots.pdf
├── docker-compose.yml
├── Dockerfile
├── README.md
└── requirements.txt
```

---

## Quick Start

### Prerequisites

- Docker Desktop (Windows/macOS) or Docker Engine + Compose plugin (Linux)
- Port `8000` available on the host

### 1. Create the environment file

```powershell
Copy-Item .env.example .env
```

```bash
cp .env.example .env
```

Edit `.env` and set a strong `POSTGRES_PASSWORD`. Keep `.env` private — it is ignored by Git.

### 2. Validate and build

```bash
docker compose config
docker compose config --services
docker compose build app
```

### 3. Start the database and apply migrations

```bash
docker compose up -d db
docker compose exec db pg_isready -U admin -d UserDetails
docker compose run --rm app alembic upgrade head
```

### 4. Start the application

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=50 app
```

### 5. Open the API

| Service | URL |
|---|---|
| Swagger UI | http://localhost:8000/docs |
| OpenAPI schema | http://localhost:8000/openapi.json |
| Health check | http://localhost:8000/health |
| Root | http://localhost:8000/ |

A healthy response looks like:

```json
{ "status": "healthy", "database": "connected" }
```

---

## API Reference

| Method | Endpoint | Description | Success |
|---|---|---|---|
| `POST` | `/users/register` | Register a new user | `201 Created` |
| `GET` | `/users` | List users (`skip`, `limit`) | `200 OK` |
| `GET` | `/users/{user_id}` | Get one user by ID | `200 OK` |
| `PUT` | `/users/{user_id}` | Update name, email or phone | `200 OK` |
| `DELETE` | `/users/{user_id}` | Delete a user | `204 No Content` |
| `GET` | `/health` | Database health check | `200 OK` |

### Example registration

```json
{
  "full_name": "Anshu Singh",
  "email": "as3115978@gmail.com",
  "password": "StrongPassword123!",
  "phone_number": "+917054586379"
}
```

### Example response

```json
{
  "id": 1,
  "full_name": "Anshu Singh",
  "email": "as3115978@gmail.com",
  "phone_number": "+917054586379",
  "created_at": "2026-11-23T08:24:10.373280Z",
  "updated_at": "2026-11-23T08:24:10.373280Z"
}
```

### Error responses

| Code | Meaning |
|---|---|
| `404 Not Found` | User ID does not exist |
| `409 Conflict` | Email address is already registered |
| `422 Unprocessable Entity` | Validation error (invalid email, short password, etc.) |

---

## Testing

The test suite runs against an isolated **in-memory SQLite** database and never touches the PostgreSQL volume.

```bash
docker compose exec app python -m pytest -vv -s -p no:cacheprovider tests/test_users.py
```

Expected result:

```text
5 passed
```

Covered scenarios: registration and listing, duplicate email, invalid email, short password, read, update, delete, and missing user (`404`).

---

## CI/CD Pipeline

The workflow at [`.github/workflows/main.yml`](.github/workflows/main.yml) runs on every push and pull request to `main`:

```text
push / PR to main
        |
        v
1. build-and-test      -> spin up postgres:16 service
                       -> install dependencies
                       -> alembic upgrade head
                       -> pytest -v
        |
        v
2. dockerbuild         -> build image with Buildx (no push)
        |
        v
3. build-and-publish   -> login to Docker Hub (push to main only)
                       -> push :latest and :<commit-sha>
                       -> print image digest
```

Required repository secrets:

| Secret | Value |
|---|---|
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub access token (Read & Write) |

---

## Docker Hub Image

Published image: **[a18n05/user-management-api](https://hub.docker.com/r/a18n05/user-management-api)**

```bash
docker pull a18n05/user-management-api:latest
docker run --rm -p 8000:8000 --env-file .env a18n05/user-management-api:latest
```

Tags:

- `latest` — most recent successful build
- `<git-sha>` — immutable tag for every published commit

> The image contains the FastAPI application only. PostgreSQL remains a separate `postgres:16` container managed by Compose.

---

## Screenshots

The complete lab evidence (terminal commands, Swagger UI operations, GitHub Actions and Docker Hub) is combined in:

**[Anshu_Singh_Anshu_Singh_Docker_Assignment_Screenshots.pdf](Anshu_Singh_Anshu_Singh_Docker_Assignment_Screenshots.pdf)**

Included demonstrations:

1. Docker Engine, Compose configuration and service health
2. Build, migrations and application logs
3. pytest results inside the container
4. Swagger UI: 5 user registrations, list, get by ID, update, delete and `404` verification
5. Health endpoint output
6. GitHub Actions run and Docker Hub repository

---

## Useful Commands

| Task | Command |
|---|---|
| Show service names | `docker compose config --services` |
| Show running services | `docker compose ps` |
| Start everything | `docker compose up -d` |
| Start database only | `docker compose up -d db` |
| Rebuild app image | `docker compose build app` |
| Follow app logs | `docker compose logs -f app` |
| Open shell in app | `docker compose exec app sh` |
| Open PostgreSQL prompt | `docker compose exec db psql -U admin -d UserDetails` |
| Stop and remove containers (keep data) | `docker compose down` |
| Stop and delete data volume | `docker compose down -v` |

> `docker compose down` preserves the `postgres_data` volume. `docker compose down -v` permanently deletes the database contents.

---

## Security Notes

This is an educational CRUD project, not a production-ready identity service.

- Keep `.env` out of Git and use `.env.example` for shareable configuration.
- Passwords are hashed with Argon2; plaintext passwords are never stored or returned.
- The database port is not published to the host by default.
- The application process runs as a non-root user inside the container.
- Authentication, authorization, TLS, rate limiting, backups, audit logging and monitoring are intentionally out of scope.

Do not expose the user listing, update or delete endpoints to the internet without adding access controls.
**Anshu Singh** — GitHub: https://github.com/as3115978-ui
