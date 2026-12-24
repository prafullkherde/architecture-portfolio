# API contracts

## Response envelope

```json
{
  "success": true,
  "data": {},
  "error": null,
  "meta": {}
}
```

## Notification port

```text
notify(eventKey, templateData, recipientHints)
```

Callers provide facts and hints only. The platform resolves enabled channels, tenant overrides, templates, recipients, and providers.

## Feature-toggle port

```text
isEnabled(tenant, featureKey, platform)
requireEnabled(tenant, featureKey, platform)
effectiveForTenant(tenant, platform)
```

The contract deliberately avoids exposing repositories or configuration tables.
