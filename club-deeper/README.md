# Club Deeper ERP — Architecture Case Study

Club Deeper is documented as a modular monolith designed for later service extraction. The reference design covers identity, CMS, education, skills, social, sport, residential, notifications, and feature toggles.

The architecture uses stable module APIs, tenant-aware data, and explicit ownership rules so that a module can move behind HTTP or an event bus without forcing callers to depend on its schema.

## Contents

- [System context](architecture/system-context.md)
- [Container architecture](architecture/container-architecture.md)
- [Deployment view](architecture/deployment-view.md)
- [ADRs](decisions/ADR-001-architecture.md)
- [Feature lifecycle](engineering/feature-lifecycle.md)
- [Verification matrix](evidence/verification-matrix.md)
