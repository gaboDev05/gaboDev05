# Hi, I'm Gabo 👋

**Senior Backend Engineer and Technical Lead.** I design Python backends with Domain-Driven Design and hexagonal architecture, and I build the AI agents and RAG systems that run on them.

I lead backend development across several products: I define the architecture, review the code and take services from the first commit to deployment.

## Architecture

- **Domain-Driven Design:** bounded contexts that own their model and talk to each other only through published contracts.
- **Hexagonal architecture:** the domain knows nothing about the framework, the database or the message broker. Ports and adapters keep them replaceable.
- **Boundaries enforced in CI:** a change that breaks a layer or crosses a context fails the build.
- **Reliable async work:** transactional outbox, message queues, and retries with backoff and jitter.

## AI agents and RAG

- **Agents with tools and handoffs:** assistants that classify intent, call business services, stream their answers and pass the conversation to a specialized agent.
- **Agents over SQL data:** natural-language questions answered with validated, read-only queries on an allowed schema.
- **RAG pipelines:** document parsing, embeddings and retrieval on Qdrant and ChromaDB, with queued ingestion that recovers stuck documents.
- **Long conversations:** incremental summaries and token budgeting to keep the context under control.
- **Hosted and open models:** OpenAI, and open models through Ollama.

## What I've been building

Most of my work lives in private repositories, so here is what it covers:

- **Ride-hailing platform:** driver matching with geospatial indexes, live location over gRPC streams, route monitoring and ETAs, payments and OTP login.
- **Multi-tenant B2B platform:** tenant isolation at the database level, automated provisioning, API keys, and sign-in with passkeys and two-step verification.
- **AI service for a CRM:** agents, knowledge bases and conversations for customer support.
- **Quoting assistant:** a multi-agent chatbot that prepares budgets, including from images and floor plans.
- **Internal FastAPI framework:** the shared foundation for our backends, covering security, permissions, persistence, rate limiting and observability.

## Tech stack

| Area | Tools |
|---|---|
| **Backend** | Python, FastAPI, SQLAlchemy (async), Pydantic, gRPC, WebSockets |
| **AI** | OpenAI Agents SDK, LangChain, LangGraph, LlamaIndex, Ollama |
| **Vector databases** | Qdrant, ChromaDB |
| **Databases** | PostgreSQL, PostGIS, MongoDB (Motor, Beanie), Redis |
| **Messaging** | RabbitMQ, PgQueuer |
| **Infrastructure** | Docker, GitHub Actions, Linux servers, Prometheus, Grafana, Loki |
| **Quality** | pytest, mypy (strict), Ruff, import-linter |
| **Frontend** | TypeScript, React |

## Background

Software Engineering at the Technological University of Havana "José Antonio Echeverría" (CUJAE).

## Contact

[LinkedIn](https://www.linkedin.com/in/gabriel-rivero-481914228/) · [Email](mailto:gabrielriverodev05@gmail.com)
