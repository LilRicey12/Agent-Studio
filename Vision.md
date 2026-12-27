# Agent-Studio Vision

Agent-Studio is a long-term engineering platform and experimental environment for understanding how to design, direct, coordinate, evaluate and improve AI agents. It has no fixed end date or final product. Individual projects within it have defined objectives and completion criteria.

The first application is [Engineering Explainers](Projects/Engineering-Explainers/README.md): AI-assisted research and autonomous production of technically accurate educational videos. It is a proving ground, not the definition of the platform.

## Learning objectives

- Understand agent architecture, harnesses, context engineering, tool integration, reusable skills and multi-agent orchestration.
- Experiment with models from different providers working together, including role specialization, independent evaluation and disagreement resolution.
- Learn to delegate implementation and repetitive administration to AI while retaining human ownership of architecture, requirements, evaluation and engineering decisions.
- Develop disciplined ways to evaluate output quality, reliability, cost and reproducibility. Preserve negative results as well as successful experiments.

Python is a practical implementation language, not the main learning objective. AI may implement, refactor and test substantial portions of the system; Jayden should understand critical design choices, inspect evidence and direct development. Do not substitute generated claims of success for actual tests.

## Engineering principles

- Build capabilities through real applications. Extract reusable abstractions when demonstrated needs justify them; avoid building a universal framework before a working vertical slice exists.
- Remain provider-independent at the architectural boundary. Start simply and expand model support when useful; compare real performance rather than assuming all models are interchangeable.
- Prefer deterministic code for tasks that have deterministic answers. Use agents for reasoning, judgment, creation and other tasks where they add value.
- Evaluate with explicit success criteria, independent checks, bounded revision loops, structured execution traces and reproducible experiments.
- Treat session documentation as delegated administration. One development session produces one central log, regardless of the projects involved.

## Autonomy: one-way and two-way doors

High autonomy is appropriate for scoped, easily reversible actions such as editing a working branch, creating disposable local artifacts, running approved tests and revising drafts. Use isolation, snapshots or version control to make rollback practical.

Actions that are irreversible, difficult to undo, externally visible, privacy-sensitive or financially consequential require explicit approval and appropriate access. Examples: publishing or uploading content, merging to the main branch, deleting important data, granting new permissions, sharing private data, or exceeding an approved spending limit. A Git revert does not undo disclosure, an external side effect or API charges. Treat uncertain reversibility as a reason to ask.

Do not grant broad credentials simply to increase autonomy. Use least privilege, local secret storage, explicit tool boundaries and budget limits. Human approval applies to a defined action or bounded scope, not an unlimited grant.

## Budget and public development

Initial experimental API budget: approximately CAD 50, separate from the existing ChatGPT subscription. This is an initial pool, not a recurring monthly authorization. Record estimated and actual expenditure when known, including retries, model calls and relevant external service charges. Obtain approval before increasing the budget.

Keep the repository public by design. Publish useful experiments, costs, limitations and engineering failures, but never credentials, private inputs, sensitive traces, or copyrighted assets without appropriate rights. Sanitize evidence before committing.

See [Roadmap.md](Roadmap.md) for the platform's next capabilities and [Documentation/Architecture.md](Documentation/Architecture.md) for initial architectural boundaries.
