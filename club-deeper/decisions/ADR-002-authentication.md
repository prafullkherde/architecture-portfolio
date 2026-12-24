# ADR-002: Keep authentication and authorization at a platform boundary

- **Status:** Accepted

Identity, RBAC, tenant resolution, and authorization are platform concerns. Domain APIs receive an authorized principal and tenant context rather than reimplementing token parsing or role rules.

This centralizes security policy, reduces inconsistent checks, and leaves a stable seam for a future identity service. Password-reset and other sensitive flows are system-locked and independently verified.
