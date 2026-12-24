# Agent workflows

## Contract-first loop

1. Discover a bounded problem.
2. Write an input/output contract or schema.
3. Generate or implement the smallest change.
4. Run deterministic tests and validation.
5. Publish a report or artifact.
6. Keep human review where ranking, safety, or product judgment is involved.

This pattern appears across the repositories: trend intelligence uses versioned JSON contracts; repository trackers score candidates before human selection; code examples pair each lesson with focused tests; scheduled GitHub Actions preserve state and publish outputs.

## Failure handling

Automation must report provider errors, invalid input, and failed verification explicitly. A missing result is not a successful empty result unless the contract says so.
