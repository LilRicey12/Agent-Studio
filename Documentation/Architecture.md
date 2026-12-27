# Architecture — Initial boundaries

**Status:** Conceptual design; no runtime implementation yet. These boundaries are hypotheses to refine through the roadmaps, not claims that components exist.

## Responsibilities

| Logical component | Responsibility |
| --- | --- |
| Application workflow | Project-specific objectives, stages, artifacts and approval checkpoints |
| Model interface | Provider-specific calls behind a small shared boundary; usage and failure information |
| Agent harness | Task context, instructions, model selection, structured result and execution lifecycle |
| Tool boundary | Scoped tools, validated arguments, isolation, timeouts and authorized effects |
| Skills | Reusable versioned task instructions, schemas and checks |
| Evaluation | Deterministic validation, independent reviews, evidence and bounded revisions |
| Run state | Checkpoints, artifact references, sanitized traces and resumption |
| Budget and approvals | Limit spend and actions; request explicit approval before irreversible or out-of-scope effects |

Build the smallest vertical slice first. Do not implement all these components merely because they are listed.

## Conceptual flow

Application input -> scoped context -> agent/model -> validated output -> bounded tool execution -> artifact -> evaluation -> accept, revise or escalate.

A workflow may use multiple providers, independent reviewers and explicit human gates. Preserve artifacts rather than repeatedly regenerating them. Keep deterministic checks outside the model when possible.

## Execution and security boundaries

- Default to local development and disposable test artifacts. Separate development code from generated code execution.
- Keep credentials in local environment variables or a secret manager. Do not pass provider keys or broad host access into generated code.
- Treat model output, tool output and external research as untrusted data. Validate tool arguments and references, and do not let retrieved instructions override authorized scope.
- Use explicit approval for one-way-door actions, new permissions, external publication and spend beyond the approved limit.
- Log model/provider identifiers, configuration, skill versions, cost and outcomes where useful; redact secrets, private context and sensitive tool output before publication.
- A private local working directory is not a public evidence directory. Commit only deliberately selected, sanitized examples and results.

## Decisions

No provider, agent library, rendering engine, storage backend or deployment platform is finalized. Evaluate choices against real requirements and record significant decisions in the central session log or a dedicated decision note when needed. Link rather than duplicate the reasoning.
