# ADR-001: Use a modular monolith with extraction-ready boundaries

- **Status:** Accepted
- **Date:** 2026-10-01

## Context

The product has multiple domains but a small delivery team. Independent services would add deployment, observability, and data-distribution cost before domain boundaries are proven.

## Decision

Start with a Maven multi-module Spring Boot modular monolith. Modules own their data and expose stable ports. Direct cross-module SQL and provider access are prohibited.

## Consequences

The team gets one deployable and transaction-friendly workflows while preserving a migration path. Boundary tests and contract discipline are required because the runtime does not enforce service isolation automatically.
