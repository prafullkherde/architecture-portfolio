# System context

## Problem

Club operations need one platform for identity, tenant administration, content, learning, communication, and residential workflows while preserving the option to split high-change or high-scale capabilities later.

## Actors and external systems

| Actor/system | Interaction |
|---|---|
| Member, guardian, staff, administrator | Uses web or future mobile clients |
| Identity provider | Issues or validates identity credentials |
| Email/SMS/WhatsApp providers | Delivers configured notifications |
| PostgreSQL | Stores tenant-scoped business data |
| Redis | Supports short-lived cache and coordination |
| GitHub Actions / operational tooling | Runs repeatable engineering and data workflows |

## Core constraints

- Domain modules may depend on the platform module, not on one another.
- Tenant scope is explicit in data and service contracts.
- Business modules emit notification events; they do not own templates or provider calls.
- Feature availability is evaluated through a port, not through direct table access.
- Every cross-module dependency must remain replaceable by an HTTP/event contract.

See the [container architecture](container-architecture.md) for the internal boundary model.
