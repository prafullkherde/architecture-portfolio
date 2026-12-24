# Deployment view

```text
Browser / mobile
      |
      v
Reverse proxy / TLS
      |
      v
Application runtime (Spring Boot)
      |              \
      v               v
 PostgreSQL         Redis
      |
      +--> Email provider
      +--> SMS / WhatsApp provider
```

## Operational principles

- Secrets are injected through environment configuration, never committed.
- Liquibase owns schema evolution and makes deployments repeatable.
- Health checks cover application readiness and provider-independent dependencies.
- Delivery failures are surfaced through logs and delivery records rather than hidden behind successful responses.
- A future split deployment keeps the same caller-facing port while replacing in-process calls with HTTP or events.
