# ADR-003: Use tenant-scoped relational data with explicit ownership

- **Status:** Accepted

PostgreSQL is the system of record. Tables carry `tenant_id` where business data is tenant-scoped; Liquibase owns schema changes. A module can read another module's data only through that module's contract.

Global defaults plus tenant overrides are resolved in the owning module. This avoids duplicating configuration and continues to work when a module receives its own database.
