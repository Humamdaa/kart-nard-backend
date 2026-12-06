# Kart Nard — Backend Engineering

A board-game rental, purchase, cafe booking, and subscription platform built with NestJS. Kart Nard connects customers with board games and gaming cafes while providing administrators with tools to manage inventory, orders, subscriptions, loyalty rewards, and business statistics.

**Collaborative project · Backend engineering · Sanad training program**

[Live website](https://kartnard.aishat.duckdns.org/) · [Original backend repository](https://github.com/Aya-Husien/kart-nard)

This repository is a portfolio overview of a project developed collaboratively. The original repository contains the application source code. The focus here is on the architecture, my contributions, and the engineering decisions behind the backend.

## Project overview

Kart Nard makes board games accessible without requiring customers to purchase them immediately. Customers can rent games for specific dates, purchase games they have previously rented and returned, discover gaming cafes, and subscribe to recurring game packages.

The main engineering challenge is maintaining consistent inventory, prices, bookings, and customer rewards while handling concurrent requests and background operations.

### Main features

| Domain | Capabilities |
|---|---|
| Authentication | Session-based login, email OTP verification, profile and address management |
| Game catalog | Categories, search, filtering, favorites, media, reviews and ratings |
| Orders | Date-based rental availability, order quotes, eligible purchases, order history and fulfillment |
| Rental management | Delivery, return inspections, inventory reconciliation and rental reminders |
| Loyalty | Automatically issued discount coupons after eligible completed orders |
| Cafes | Cafe applications, game listings, reservations and ownership-based management |
| Subscriptions | Membership packages, weekly game selections, generated orders and expiration |
| Administration | Catalog management, order processing, coupon management and business statistics |
| AI assistant | Gemini-powered website assistant with controlled backend function calls |

## My contributions

My backend work focused on the order and rental lifecycle, database design, reliability, and engineering quality. I contributed to the following areas as part of the team:

- **Database design:** relational modeling, Sequelize migrations, constraints, indexes and schema evolution.
- **Orders and inventory:** rental-date validation, availability checks, purchase eligibility, order status transitions and return inspections.
- **Pricing and loyalty:** shared quote/order calculations, refundable security deposits, coupon redemption, scheduled loyalty rewards and transactional consistency.
- **Authentication and background processing:** email OTP activation, asynchronous email delivery, rental reminders and recovery of pending jobs.
- **Testing and delivery:** unit and integration test design, isolated PostgreSQL E2E scenarios, concurrency and rollback checks, CI/CD and technical documentation.

These are areas of contribution within a shared codebase, not a claim of sole authorship of every feature.

## Technology stack

| Layer | Technologies |
|---|---|
| Application | NestJS, TypeScript, Node.js, Express |
| Database | PostgreSQL, Sequelize, Sequelize CLI migrations |
| Cache and queues | Redis, BullMQ |
| Scheduled operations | NestJS Schedule |
| Security | Server-side sessions, Argon2id, email OTP, guards, CSRF protection, Helmet |
| API documentation | Swagger / OpenAPI |
| Testing and quality | Vitest, node:test, Oxlint |
| Delivery | GitHub Actions, SSH, PM2 |
| AI integration | Google Gemini API |

## System architecture

The backend follows a **modular monolith** architecture. Each domain is organized into NestJS modules, with controllers, services, repositories, DTOs and policies where appropriate. This provides clear boundaries while retaining the benefits of a single deployment and shared relational transactions.

![Kart Nard system architecture](assets/architecture.svg)

- **PostgreSQL** is the source of truth for business data and server-side sessions.
- **Redis** supports list caching, BullMQ job queues and temporary AI assistant drafts.
- **Background workers** process email and notification delivery outside the request lifecycle.
- **Scheduled jobs** handle loyalty rewards, rental reminders, reservation recovery and subscription expiration.
- **Gemini API** powers the website assistant through approved backend tools; order creation requires explicit customer confirmation.

## Database design

The relational schema models users, roles, games, orders, rental periods, coupons, cafe reservations, subscriptions and related records. The supplied project snapshot contains 29 application tables.

[View the complete database ERD (SVG)](assets/erd.svg)

![Full database ERD](assets/erd.svg)

Database integrity is enforced through migrations, foreign keys, unique and check constraints, indexes and PostgreSQL range-based booking constraints. Automatic schema synchronization is disabled.

## Engineering highlights

| Challenge | Implemented approach |
|---|---|
| Preventing overbooking | Date-range availability queries, peak reservation calculations and transactional game-row locking |
| Concurrent order requests | READ COMMITTED transactions, deterministic lock ordering and revalidation after acquiring locks |
| Financial consistency | Shared pricing logic for quotes and order creation, integer minor-unit arithmetic and DECIMAL storage |
| Coupon misuse | Transactional redemption, usage limits, ownership and validity checks; advisory locks for scheduled rewards |
| Slow database reads | Batch queries, selected attributes, server-side filtering, pagination and targeted indexes |
| Repeated catalog requests | Redis cache-aside for categories and cafe lists, ten-minute TTL, versioned invalidation and database fallback |
| Slow or failed notifications | BullMQ workers, retries, durable outbox records and scheduled recovery |
| Expensive statistics | Set-based SQL aggregations and bounded query execution |
| Large HTTP responses | Express response compression |

### Rental availability and inventory

A future reservation is not the same as a physically rented copy. The backend calculates commitments over requested date ranges and tracks physical inventory separately. PostgreSQL range queries and indexes support availability checks, while transactions and row locks protect concurrent changes.

### Pricing and coupons

The backend is the pricing authority. A read-only quote and order creation use the same calculator, and the price is checked again before an order is saved.

```text
Rental fee      = daily rental price × quantity × rental days
Security deposit = 25% of rental fee (before discount)
Coupon discount  = 10% of rental fee for an eligible loyalty coupon
Final total      = rental fee + security deposit − discount
```

The refundable deposit is excluded from the coupon discount and fulfilled revenue. Purchases do not include rental deposits. The snapshot does not include a delivery fee.

### Asynchronous processing and caching

Redis-backed BullMQ queues decouple notification delivery from HTTP requests. Durable pending records and scheduled recovery help retry work after failures. Cron jobs and database locking protect loyalty issuance from duplicate crediting.

Public category and cafe lists use Redis cache-aside with versioned invalidation after changes, a ten-minute TTL and a database fallback. Live inventory and financial calculations are not served from this list cache.

## Authentication and authorization

The system uses server-side sessions, Argon2id password hashing and email OTP verification. Access control combines **ADMIN** and **CUSTOMER** roles with resource ownership checks. Cafe owners are customers associated with a cafe, not an additional role.

![Authorization design](assets/authorization.svg)

Protected operations use role-specific guards and service-level validation. State-changing requests also use CSRF protection. The original source remains the authoritative reference for individual route permissions.

## Testing strategy

Tests cover isolated business logic, service behavior, actual PostgreSQL transactions and HTTP workflows. Scenarios include rental availability, pricing, coupon redemption, concurrent requests, rollback, OTP activation and rental reminders.

Run the following commands from the **original backend repository**, not this documentation-only portfolio repository:

```bash
npm ci
npm run lint:check
npm run build
npm run test
npm run test:cov
npm run test:e2e
```

Targeted integration commands:

```bash
npm run test:orders
npm run test:e2e -- --coupons-only
npm run test:e2e -- --app-only
```

The integration runner creates a dedicated local test database, applies real migrations, seeds isolated accounts and starts a temporary API instance. Local PostgreSQL and Redis must be available. Never run integration tests against production data.

## CI/CD and deployment

The project's documented GitHub Actions workflow design separates linting, compilation, unit tests, database integration, migration safety, dependency auditing and repository hygiene. Deployment uses SSH to execute the server-side build, migration and PM2 reload process.

![CI/CD pipeline](assets/pipeline.svg)

The pipeline diagram describes the supplied workflow snapshot; current workflow runs and branch protection are not independently verified here.

## AI tools

- **ChatGPT:** architecture discussions, feature planning, debugging, test design and documentation.
- **Claude:** coding, implementation assistance, refactoring and code review.
- **Gemini API:** runtime integration for the website AI assistant, using an environment-configured API key and controlled function calling.

AI tools support development; the engineering team remains responsible for code review, business rules, security, testing and merge decisions.

## Run locally

Clone the original backend project if you have access. Configure a local PostgreSQL database, Redis, session and OTP secrets, and development SMTP settings using the project's environment configuration. Keep credentials out of Git.

```bash
git clone https://github.com/Aya-Husien/kart-nard.git
cd kart-nard
npm ci
npm run migration:run
npm run seed
npm run start:dev
```

- REST API: `http://localhost:3000/api/v1`
- Swagger UI: `http://localhost:3000/api/docs`
- OpenAPI JSON: `http://localhost:3000/api/docs-json`

Swagger is available in non-production environments. The website assistant requires a configured Gemini API key for live model calls.

## Project links and collaboration

| Resource | Link |
|---|---|
| Live application | [Kart Nard](https://kartnard.aishat.duckdns.org/) |
| Original source | [Aya-Husien/kart-nard](https://github.com/Aya-Husien/kart-nard) |
| Portfolio author | [Humam Daas](https://github.com/Humamdaa) |
| Collaborative repository owner | [Aya-Husien](https://github.com/Aya-Husien) |

Developed collaboratively during the Sanad backend engineering training program. This portfolio acknowledges the team and the original repository rather than presenting the entire project as an individual implementation.

---

*Scope: This overview reflects the supplied `last_version.zip` source snapshot and previously supplied CI/CD workflow files. Ordinary customer order cancellation and Telegram AI integration are not presented as completed features. No current live-site check, test run, coverage measurement or performance benchmark is claimed.*
