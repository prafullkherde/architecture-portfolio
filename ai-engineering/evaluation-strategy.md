# Evaluation strategy

Evaluation is layered:

| Layer | Question |
|---|---|
| Schema | Is the artifact structurally valid? |
| Deterministic behavior | Do tests and invariants pass? |
| Scope | Did the run change only permitted files? |
| Quality | Is the result useful against a rubric? |
| Human review | Should the result be accepted, learned from, or revised? |

The repositories favor offline fixtures and fake providers so validation is repeatable without network or model availability. Production integrations are then exercised with smoke checks and operational health artifacts.

## Portfolio takeaway

AI adds leverage at the generation and discovery stages, but architecture keeps authority with contracts, tests, bounded permissions, and explicit human decisions.
