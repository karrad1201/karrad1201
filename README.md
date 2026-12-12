# Dmitry Kara

**Backend & Platform Engineer · Python, Go, Rust**

[Portfolio](https://karrad.tech/en/) · [Résumé](https://karrad.tech/en/resume) · [Telegram](https://t.me/Karrrad) · [Email](mailto:karad120109@gmail.com)

I started out building services for freelance clients. Today I work on backend architecture, AI infrastructure and performance across language boundaries. I also lead development of a university knowledge service.

## Current work

**Neurodemic · Software Developer at Ruspromfinans**

Since 19 November 2026

I’m refactoring screenplay outline generation for an AI film studio. I set up S3 storage for staging and coordinate parallel development with AI agents, code review and integration. I’m designing an agent model that separates reasoning, task context and access permissions.

**Algotrade Platform · Backtesting and simulation**

A running session crashed when a settings handler tried to read six fields missing from the request model. I added the fields and wrote a test that parses Python code to catch mismatches before the service starts. I also added a market regime filter and checked it on historical data. [IAR](https://github.com/karrad1201/IAR) is the early Rust scoring engine.

## Selected projects

### [UUST Knowledge Base](https://github.com/wprojectsuust/knowledge_base) · [Live demo](https://karrad.tech/uunit/)

As lead developer, I owned the architecture, backend, frontend and deployment. The assistant answers student questions using university sources. A single message can ask about a class and how to get there. The backend runs independent lookups concurrently, and the UI shows progress and source links. My teammate handled the ML models, embeddings and semantic retrieval.

FastAPI · PostgreSQL · TypeScript · Next.js · Docker · GitHub Actions

### Cliental / LeadBot

As tech lead I connected the API and message workers through Redis Streams. To speed up morphological search across Telegram messages, I moved computation to Go and batched calls from Python through Cython and cgo.

### [Visit Kalmykia](https://github.com/karrad1201/ticketsbackend)

I worked on the Kotlin and Spring Boot backend for a ticketing platform with a mobile app and web dashboard. I added free events and image galleries, fixed image uploads and made sure files survived deployments.

### [Studlenta](https://github.com/wprojectsuust/studlenta) · [Live demo](https://karrad.tech/studlenta)

For our university hackathon I implemented the moderation workflow and image processing for an events feed. The server generates 640 px previews, and the browser selects a suitable image with `srcset`. [Our team measured](https://github.com/wprojectsuust/studlenta/blob/main/docs/adr/0013-read-cache.md) about **0.4 MB for eight previews**, down from 4 MB for the original images.

FastAPI · asyncpg · PostgreSQL · Next.js · Docker

## Research and earlier work

- **CPE Research** — exploring chess endgame classes and checking simplifications against Syzygy tablebases, including the fifty-move rule.
- **ElbrusVPN** — moving a Python service to Go microservices.
- **[DTAP](https://github.com/karrad1201/DTAP-golang)** — device-bound two-tier authentication in Go.

I study Software Solutions Development at Ufa University of Science and Technology (since 2026). I work primarily in Python, Go and Rust, with Kotlin, TypeScript, C and Cython for application and native code.
