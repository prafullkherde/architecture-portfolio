# Feature lifecycle

1. **Frame:** define user outcome, owner, tenant scope, and non-goals.
2. **Boundary:** identify the owning module and caller contract.
3. **Contract:** document API/event shapes and failure behavior.
4. **Implement:** keep SQL, providers, and configuration behind the owner.
5. **Verify:** add unit, integration, contract, and workflow checks.
6. **Operate:** expose health, logs, metrics, and rollback signals.
7. **Extract later:** replace the in-process adapter without rewriting callers.

This lifecycle is also used in the AI projects: contracts are written before provider/model choice, and deterministic checks decide whether an automated run is acceptable.
