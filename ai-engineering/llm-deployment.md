# LLM deployment: verified workers, not autonomous truth

The `any-model-deploy-run` project treats a model as a replaceable worker. A planner writes a task packet; a worker edits only the allowed scope; a deterministic verifier runs tests and file-scope checks. The harness talks to the configured endpoint/model tag, so execution can move between a local machine and rented GPU.

```text
Planner --> JSON task packet --> Worker/model --> Files
   |                                      |
   +------------ deterministic verifier <-+
```

## Design principles

- Model selection is an infrastructure choice, not a business contract.
- The model never grades itself.
- Task scope, test command, and expected artifacts are explicit.
- Smoke tests and health checks distinguish “reachable” from “correct.”
- Failed runs remain inspectable through state and attempt records.
