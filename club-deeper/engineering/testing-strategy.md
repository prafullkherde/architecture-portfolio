# Testing strategy

| Level | Verifies |
|---|---|
| Unit | Rendering, resolution, ranking, validation, and policy rules |
| Contract | Stable request/response/event shapes |
| Integration | Liquibase schema, tenant filtering, adapters, and persistence |
| Workflow | Scheduled jobs, retries, permissions, and artifact publication |
| Smoke | Health endpoints, dashboards, and representative end-to-end paths |

Tests should fail for boundary violations, missing tenant scope, invalid contracts, and false-success automation. The model or provider must not be the judge of its own output.
