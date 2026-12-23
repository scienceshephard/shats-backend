# SHATS backend

Maven multi-module build for the SHATS Spring Boot microservices. The root
`pom.xml` aggregates the modules and centralizes the Spring Boot and Spring
Cloud dependency versions.

## Modules

- `shats-common`: shared library for code used by multiple services
- `discovery-server`: Eureka service registry
- `config-server`: Spring Cloud Config, using the local `config-repo/` directory
- `api-gateway`: public API entry point
- `identity-service`, `patient-service`, `scheduling-service`,
  `consultation-service`, `payment-service`, `emergency-service`,
  `content-service`, `notification-service`

The services keep their own databases. Set connection details through
environment variables; do not point multiple services at the same schema.

## Build

Requires JDK 17 and Maven 3.9 or newer.

```sh
mvn -N validate
mvn -DskipTests package
```

To build one service and any reactor dependencies:

```sh
mvn -pl patient-service -am package
```

## Local infrastructure

`docker compose up -d` starts a separate PostgreSQL instance for each business
service and RabbitMQ for asynchronous events. The default credentials are for
local development only. Configure production credentials with a secret store.

Start the config server first, then Eureka, then the gateway and business
services. Config Server serves shared defaults from `config-server/config-repo`
and can be overridden with `CONFIG_REPO`.

## Frontend integration

The Next.js client in the sibling `shats` project defaults to
`NEXT_PUBLIC_API_GATEWAY=http://localhost:8080`. Set
`NEXT_PUBLIC_MODE=production` in its `.env.local` to make the UI send requests;
its development mode uses sample data. The service-specific variables such as
`NEXT_PUBLIC_API_DOCTORS` and `NEXT_PUBLIC_API_PRESCRIPTIONS` are optional and
fall back to the gateway URL.

The gateway routes the frontend's resource paths to their owning service:

| Frontend API group | Backend destination |
| --- | --- |
| `auth` | `identity-service` |
| `patients` | `patient-service` |
| `doctors` | `identity-service`, `scheduling-service`, `patient-service`, and `payment-service` by path |
| `appointments` | `scheduling-service` |
| `consultations`, `prescriptions` | `consultation-service` |
| `payments` | `payment-service` |
| `emergency` | `emergency-service` |
| `chw` | `identity-service`, `patient-service`, and `scheduling-service`; offline sync is a gateway fan-out |
| `content` | `content-service` |
| `notifications` | `notification-service` |

Gateway routes use Eureka service discovery (`lb://...`) and preserve the
frontend's request paths. CORS allows `http://localhost:3000`; override it with
`FRONTEND_ORIGIN` when the frontend runs elsewhere. The `/chw/sync` and
`/chw/sync/status` endpoints still need their gateway fan-out implementation.

## Configuration conventions

- Store timestamps in UTC and serialize them as ISO-8601.
- Store money as integer kobo (`BIGINT`).
- Use Flyway migrations and `spring.jpa.hibernate.ddl-auto=validate`.
- Keep each service's database private to that service.
- Make write endpoints idempotent, particularly for offline sync and payment
  callbacks.

See the backend proposal in the sibling frontend repository's `BACKEND.md` for
the domain boundaries, API contract, data model, and delivery phases.
