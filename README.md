# Hi, I'm Gabo 👋

**Senior Backend Engineer and Technical Lead.** I design and build Python backends where concurrency, security and data integrity matter: real-time systems, multi-tenant platforms and booking engines.

I lead backend development across several products: I define the architecture, review the code and take services from the first commit to deployment.

## What I've been building

Most of my work lives in private repositories, so here is what it covers:

- **Ride-hailing platform:** driver matching with geospatial indexes, live location over gRPC streams, route monitoring and ETAs, payments and OTP login.
- **Multi-tenant B2B platform:** tenant isolation at the database level, automated provisioning, API keys, and sign-in with passkeys and two-step verification.
- **Car rental and hotel platforms:** roles and permissions, session management, audit history, and background jobs with a transactional outbox.
- **Internal FastAPI framework:** the shared foundation for our backends, covering security, permissions, persistence, error handling, rate limiting and observability.

## Tech stack

| Area | Tools |
|---|---|
| **Backend** | Python, FastAPI, SQLAlchemy (async), Pydantic, Alembic, gRPC |
| **Data** | PostgreSQL, PostGIS, Redis, H3 |
| **Messaging** | RabbitMQ, PgQueuer, transactional outbox |
| **Infrastructure** | Docker, GitHub Actions, Linux servers, Prometheus, Grafana, Loki |
| **Quality** | pytest, mypy (strict), Ruff, import-linter |
| **Frontend** | TypeScript, React |

## How I work

- Business rules that must never break are enforced in the database, not only in the code.
- Race conditions get a test that reproduces them before they get a fix.
- Architecture decisions are written down, including the options we rejected.

## Background

Software Engineering at the Technological University of Havana "José Antonio Echeverría" (CUJAE).

## Contact

[LinkedIn](https://www.linkedin.com/in/gabriel-rivero-481914228/) · [Email](mailto:gabrielriverodev05@gmail.com)
