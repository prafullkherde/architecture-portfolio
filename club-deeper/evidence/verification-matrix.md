# Verification matrix

| Claim | Evidence pattern | Acceptance signal |
|---|---|---|
| Modules are independently understandable | Module ownership and API docs | No cross-module SQL |
| Tenant isolation is preserved | Tenant-aware integration tests | A tenant cannot read another tenant's rows |
| Notifications are configurable | Event/template/recipient resolution tests | Caller contains no copy or provider call |
| Feature flags are centralized | Port tests and admin contract tests | Unassigned tenant evaluates disabled |
| AI changes are trustworthy | Deterministic command + file-scope check | Run passes without model self-grading |
| Scheduled automations are repeatable | Workflow smoke tests and state fixtures | Re-run is idempotent or explicitly reported |
| Small examples teach behavior | Focused README + tests | Example fails before fix and passes after |
