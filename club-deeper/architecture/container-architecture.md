# Container architecture

```text
Web / mobile clients
        |
        | REST + JWT
        v
Spring Boot modular monolith
  +-- Platform: identity, RBAC, CMS, notifications, audit, feature toggles
  +-- Education
  +-- Skills
  +-- Social
  +-- Sport
  +-- Residential
        |
        +--> PostgreSQL (tenant_id, module-owned tables)
        +--> Redis (cache / coordination)
        +--> Provider adapters (email, SMS, WhatsApp)
```

## Boundary rules

1. Each module owns its tables and exposes application-level contracts.
2. Callers use ports such as `NotificationService.notify(eventKey, data, hints)` and `FeatureTogglePort.isEnabled(...)`.
3. Tenant overrides resolve over global defaults without changing caller contracts.
4. Provider credentials remain configuration of the owning platform boundary.

## Extraction target

```text
Calling service --HTTP/event--> Owning service --> Service-owned database
```

The first extraction candidates are notifications and feature toggles because their contracts are already explicit and their data ownership is concentrated.
