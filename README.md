# Travel Planner

[![Backend CI](https://github.com/sh-toqa/travel-planner/actions/workflows/backend-ci.yml/badge.svg)](https://github.com/sh-toqa/travel-planner/actions/workflows/backend-ci.yml)
![Java 21](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot 4.1](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?logo=springboot&logoColor=white)
![Spring AI 2.0](https://img.shields.io/badge/Spring%20AI-2.0-6DB33F?logo=spring&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)

A Spring Boot backend that turns trip preferences into a **validated, day-by-day itinerary generated with AI**.
The model is treated like any other unreliable external service: its output is parsed into typed records,
checked against business rules, repaired once if needed, and generated in the background with bounded retries.

> **Status:** the backend API is complete and tested. The React frontend is in progress
> (login and sign-up screens exist but are not yet connected to the API).

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [How itinerary generation works](#how-itinerary-generation-works)
- [Design decisions](#design-decisions)
- [API overview](#api-overview)
- [Running locally](#running-locally)
- [Tests and CI](#tests-and-ci)
- [Project structure](#project-structure)
- [Roadmap](#roadmap)

## Features

- **Trips** – create, list, update and delete trips with a destination, dates, budget level
  (`BUDGET`, `BALANCED`, `PREMIUM`), pace (`RELAXED`, `MODERATE`, `ACTIVE`) and travel vibes
  (`ADVENTURE`, `CULTURE`, `FOOD`, `ROMANTIC`, `NATURE`, `URBAN`).
  Users only ever see their own trips; anyone else's trip returns `404`.
- **AI itinerary generation** – Gemini (via Spring AI) produces a structured plan: days, timed activities,
  categories, cost levels and real places.
- **Output validation and repair** – generated plans are checked for the right days and dates, valid times,
  ordering and overlaps. Invalid plans get **one** repair attempt with the errors fed back to the model;
  softer issues (e.g. a high-cost activity on a balanced budget) are saved as warnings.
- **Asynchronous jobs** – generation returns `202 Accepted` with a job to poll, runs on a bounded worker pool,
  allows one active generation per trip (enforced by the database), and survives restarts cleanly.
- **Consistent errors** – every error is an RFC 9457 problem detail with a stable `code`.
- **API documentation** – OpenAPI document and Swagger UI generated from the code.

## Tech stack

| Area | Technology |
|---|---|
| Language / framework | Java 21, Spring Boot 4.1 |
| AI | Spring AI 2.0 (`ChatClient`, structured output) with Google Gemini |
| Persistence | PostgreSQL, Spring Data JPA / Hibernate, Flyway migrations |
| Security | Spring Security (HTTP Basic for now, stateless) |
| API docs | springdoc-openapi 3 (Swagger UI) |
| Testing | JUnit 5, MockMvc, Testcontainers (PostgreSQL), Awaitility, a scripted fake AI model |
| CI | GitHub Actions (build and test on every backend change) |
| Frontend (in progress) | React 19, Vite, Tailwind CSS 4 |

## How itinerary generation works

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Spring Boot API
    participant DB as PostgreSQL
    participant W as Worker (bounded pool)
    participant AI as Gemini (Spring AI)

    C->>API: POST /trips/{id}/itinerary/generate
    API->>DB: check ownership, insert job PENDING<br/>(one active job per trip)
    API-->>C: 202 Accepted + Location: /generation-jobs/{jobId}
    API->>W: run job
    W->>AI: system rules + trip context → structured JSON
    AI-->>W: ItineraryDraft
    W->>W: validate (errors / warnings)
    opt invalid
        W->>AI: same request + list of problems (one repair)
        AI-->>W: corrected draft
    end
    W->>DB: replace itinerary, job SUCCEEDED (or FAILED with code)
    C->>API: GET /generation-jobs/{jobId} … then GET /trips/{id}/itinerary
```

Example: a generated 5-day Tokyo itinerary returned by `GET /trips/{id}/itinerary`:

![Generated itinerary in Swagger UI](docs/images/generated-itinerary.png)

## Design decisions

- **Structured output, not free text.** The model's reply is mapped to Java records (`ItineraryDraft`);
  Spring AI derives a JSON schema from them and sends it with the prompt.
- **Validate before saving.** A pure-Java `ItineraryValidator` checks the draft against the trip, so a bad
  plan never replaces a good one. Errors trigger a single repair call; more retries rarely help and multiply cost.
- **Prompt injection defence.** Fixed rules live in the system message; user-written text is fenced inside
  `<preferences>` tags in the user message, and the model has no tools that could read or change data.
- **Bounded external calls.** The Gemini client has a request timeout and no SDK-level retries, and Spring AI
  retries are limited, so an overloaded provider fails a job within seconds instead of minutes.
- **No message broker.** Jobs are rows in PostgreSQL run by an in-process executor (2 workers, queue of 20;
  extra requests are rejected rather than piling up). A partial unique index guarantees one active job per
  trip, and interrupted jobs are marked failed at startup.
- **Ownership in the query.** Trips are only loaded by id *and* owner, so another user's trip is
  indistinguishable from a missing one.
- **Schema owned by Flyway.** Hibernate only validates; constraints such as date ranges, allowed enum values
  and coordinate pairs are enforced in the database too.
- **No N+1.** The itinerary tree is loaded in a constant number of queries (entity graph + batch fetching).

## API overview

Full interactive documentation: `http://localhost:8080/swagger-ui.html`

![Swagger UI showing the Travel Planner API](docs/images/swagger-ui.png)

| Method | Path | Description |
|---|---|---|
| POST | `/auth/register` | Create an account (public) |
| POST | `/auth/login` | Check credentials (public) |
| GET | `/users/me` | Current user |
| POST / GET | `/trips` | Create a trip / list your trips (paged, sortable) |
| GET / PUT / DELETE | `/trips/{id}` | Read, replace (optimistic locking) or delete a trip |
| POST | `/trips/{id}/itinerary/generate` | Start AI generation → `202` + job |
| GET | `/generation-jobs/{jobId}` | Job status: `PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED` |
| GET | `/trips/{id}/itinerary` | The generated itinerary with days, activities and warnings |

### Error codes

Every error body is a problem detail with a `code` field:

| Status | Code | When |
|---|---|---|
| 400 | `VALIDATION_FAILED` | Invalid request body, parameters or sort field |
| 401 | `INVALID_CREDENTIALS` | Wrong email or password |
| 404 | `TRIP_NOT_FOUND`, `ITINERARY_NOT_FOUND`, `JOB_NOT_FOUND` | Missing, or not owned by you |
| 409 | `EMAIL_TAKEN` | Email already registered |
| 409 | `VERSION_CONFLICT` | Trip was changed since you read it |
| 409 | `GENERATION_IN_PROGRESS` | The trip already has an active generation job |
| 422 | `AI_OUTPUT_INVALID` | The model's plan was still invalid after the repair attempt |
| 503 | `AI_UNAVAILABLE` | The AI provider is down or overloaded |
| 500 | `INTERNAL_ERROR` | Unexpected error |

## Running locally

**Prerequisites:** Java 21, PostgreSQL, Docker (for tests), a Gemini API key
([Google AI Studio](https://aistudio.google.com); the free tier is enough), and Node.js for the frontend.

### Backend

1. Create a database named `travel_planner` and a user that owns it.
2. Set environment variables (never commit the key):
   ```bash
   export DB_USERNAME=your_db_user
   export DB_PASSWORD=your_db_password
   export GEMINI_API_KEY=your_key
   ```
3. Run the backend — Flyway creates the schema on startup:
   ```bash
   cd backend && ./mvnw spring-boot:run
   ```
4. Open `http://localhost:8080/swagger-ui.html`, register a user with `POST /auth/register`,
   then click **Authorize** and log in with HTTP Basic.

### Frontend (work in progress)

```bash
cd frontend
npm install
npm run dev
```

Vite serves the app at `http://localhost:5173`.

## Tests and CI

```bash
cd backend && ./mvnw test
```

Docker must be running. Integration tests start PostgreSQL with Testcontainers (Flyway runs every migration)
and replace Gemini with a scripted fake model, so they need no database setup, no API key and no network.
They cover authentication, trip ownership and versioning, and the full asynchronous generation flow:
success, repair, unrepairable output, provider outage and one active job per trip.
`ItineraryValidator` also has its own unit tests.

[GitHub Actions](.github/workflows/backend-ci.yml) runs `./mvnw verify` on every push to `master` and every
pull request that touches the backend, and uploads the test reports if the build fails.

## Project structure

```
travel-planner/
├── backend/                 Spring Boot API
│   └── src/main/
│       ├── java/dev/toqash/travelplannerbackend/
│       │   ├── auth/        registration, login
│       │   ├── user/        user entity, current user, email normalisation
│       │   ├── trip/        trips: entity, validation, CRUD with ownership
│       │   ├── itinerary/   itinerary, days and activities; read model
│       │   ├── planner/     AI generation: prompts, structured output, validator, async jobs
│       │   ├── common/      shared API types (paging, errors)
│       │   └── config/      security, error handling, OpenAPI
│       └── resources/
│           ├── db/migration/   Flyway migrations
│           └── prompts/        prompt templates
├── frontend/                React + Vite + Tailwind client (in progress)
├── docs/images/             README screenshots
└── .github/workflows/       CI
```

## Roadmap

- [ ] JWT access and refresh tokens (replacing HTTP Basic)
- [ ] AI tool calling with a places API for real venues and coordinates
- [ ] Observability: AI latency, token usage and failure metrics
- [ ] Frontend: connect login/sign-up, then trips, generation progress and itinerary view
- [ ] Manual itinerary editing (move, reorder, lock activities)
