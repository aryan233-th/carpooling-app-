# Aao — Carpooling backend architecture proposal

This repository documents a proposed carpooling backend. It currently contains design documentation and a license, not an implemented or deployed service.

## Proposed architecture

A modular monolith using NestJS and TypeScript, PostgreSQL/PostGIS for transactional and geospatial queries, Redis for caching and rate limiting, and RabbitMQ for asynchronous notifications where justified.

```mermaid
flowchart LR
  Client --> API[NestJS API - proposed]
  API --> DB[(PostgreSQL / PostGIS)]
  API --> Cache[(Redis)]
  API --> Queue[RabbitMQ]
```

## Proposed modules

Authentication, user profiles, rides, geospatial matching, bookings and payment integration. Seat availability must be enforced with database transactions and constraints; Redis locks alone are not sufficient to guarantee booking integrity. Payment webhooks require signature verification and idempotent processing.

## Implementation roadmap

1. Establish a reproducible local environment and database schema.
2. Implement authentication and ride management.
3. Implement geospatial matching and atomic seat reservation.
4. Add payment integration and asynchronous notifications.
5. Test concurrency, failure recovery, authorization and performance.

## Running the project

There is no executable implementation in this repository yet. Installation commands, API endpoints and deployment instructions will be documented after implementation and verification.

## License

Apache-2.0; see LICENSE.
