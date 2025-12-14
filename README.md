# carpooling-app-
A carpooling platform that connects drivers with available seats to passengers traveling on similar routes. The backend handles user authentication, ride creation, geo-based matching, seat booking with locking, secure payments, cancellations, penalties, and real-time notifications, ensuring scalability, data consistency, and production-grade .


---

#🚗 Aao Carpooling Backend System##1. OverviewAao is a production-ready, highly-scalable carpooling platform designed on a **Modular Monolith** architecture. This system prioritizes transaction integrity, low-latency geospatial queries, and asynchronous communication.

###Key Technologies| Component | Technology | Rationale |
| --- | --- | --- |
| **Runtime** | Node.js (NestJS, TypeScript) | Enforces SOLID principles, dependency injection, and clean architecture. High performance for I/O-bound tasks. |
| **Database** | PostgreSQL + PostGIS | Guarantees ACID compliance for critical booking/payment transactions. PostGIS is essential for advanced geospatial matching and indexing. |
| **Cache/PubSub** | Redis | Used for high-speed session management, distributed locks (seat reservation), rate limiting, and real-time driver location tracking (via GeoSet). |
| **Message Queue** | RabbitMQ | Handles asynchronous, non-critical tasks like user notifications, penalty calculations, and long-running reports. Decouples services. |
| **API/Auth** | RESTful API / JWT | Standard mobile-friendly interface with stateless authentication using JWT and refresh token rotation. |

##2. System ArchitectureThe application is logically segmented into core domains, ensuring maintainability and clear ownership:

* **Auth Module:** Handles user registration, JWT generation, and token validation.
* **User Module:** Manages user profiles, roles (Driver/Passenger), and ratings.
* **Ride Module:** Manages ride creation, driver route definition, and ride lifecycle (`SCHEDULED`, `ACTIVE`, `COMPLETED`).
* **Matching Engine:** The core geospatial logic responsible for finding route overlap candidates using PostGIS.
* **Booking Module:** Manages the critical booking transaction, seat locking (Redis), and status updates.
* **Payment Module:** Integrates with payment gateways (via Webhooks) and manages payment intent status.

##3. Local Development Setup###Prerequisites* Docker and Docker Compose
* Node.js (LTS version)
* Git

###Setup Steps1. **Clone Repository:**
```bash
git clone git@github.com:aao/backend.git
cd backend

```


2. **Environment Variables:**
Create a `.env` file based on `.env.example`.
* Set database credentials (`POSTGRES_USER`, `POSTGRES_PASSWORD`).
* Set JWT secrets (`JWT_SECRET`).
* Set Google Maps API Key (`Maps_API_KEY`).


3. **Start Services (Docker Compose):**
This command spins up the required infrastructure (Postgres, Redis, RabbitMQ).
```bash
docker-compose up -d

```


4. **Install Dependencies & Run:**
```bash
npm install
npm run start:dev

```


The application will be accessible at `http://localhost:3000`.

###Database InitializationThe first time running the setup, ensure PostGIS is enabled and schemas are created:

```bash
# Run database migrations
npm run migration:run

```

*Note: The initial migration script MUST include `CREATE EXTENSION IF NOT EXISTS postgis;*`

##4. API Endpoints (Core Contracts)| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| `POST` | `/api/v1/auth/login` | Authenticate user (returns JWT/Refresh) | None |
| `POST` | `/api/v1/rides` | Driver creates a new ride (requires `route_polyline`). | Required (Driver Role) |
| `GET` | `/api/v1/rides/search` | **Search Endpoint:** Finds matching rides based on origin/destination coordinates (PostGIS Query). | Required |
| `POST` | `/api/v1/bookings` | Initiate a booking and request a seat lock (Redis). | Required (Passenger Role) |
| `POST` | `/api/v1/payments/webhook` | **Gateway Webhook Listener** for payment confirmation. | None (Signature verification) |
| `PUT` | `/api/v1/rides/{id}/status` | Driver starts or completes a ride. | Required (Driver Role, Ownership Check) |

##5. Deployment (CI/CD)The application is deployed using Docker containers.

1. **Build Image:** `docker build -t aao-backend:latest .`
2. **Deployment Target:** AWS EKS/ECS (or GCP GKE).
3. **Key Considerations:**
* **Scaling:** The API layer is horizontally scalable. The `Matching Engine` logic should be optimized for CPU efficiency.
* **Secrets:** All secrets managed via AWS Secrets Manager or HashiCorp Vault.
* **Health Check:** Standard Kubernetes liveness/readiness probe on `/health`.



##6. Important Architectural Caveats1. **Seat Concurrency:** We use Redis Distributed Locks (`Redlock`) during the `POST /bookings` process to prevent double-booking the last seat. This is a **critical section**.
2. **Payment Trust:** Booking confirmation is **NEVER** trusted from the client. It relies exclusively on the **Payment Gateway Webhook** hitting the `/api/v1/payments/webhook` endpoint.
3. **Performance:** The `rides/search` API must return within 100ms. If search latency increases, review the PostGIS indexing strategy and Redis caching layer.
