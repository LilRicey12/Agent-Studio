# Agent-Studio Platform Roadmap

This is a living capability roadmap, not a fixed endpoint or a deadline-driven curriculum. Each milestone has a practical deliverable and a way to verify it. Work on the next capability needed by an active project; split milestones across sessions or revise their order when evidence warrants it.

**Current state:** Documentation foundations only. No APIs, agents or execution harness implemented.
**Recommended next step:** A00 — AI-native development environment.

Status vocabulary: Not started / In progress / Complete / Paused. Completion requires evidence, linked from a central session log or experiment. All initial milestones are not started.

| ID | Capability | Prerequisites | Status |
| --- | --- | --- | --- |
| A00 | AI-native development environment | None | Not started |
| A01 | Secure model access and cost visibility | A00 | Not started |
| A02 | Minimal single-agent harness | A01 | Not started |
| A03 | Structured outputs and validation | A02 | Not started |
| A04 | Bounded tool execution | A02, A03 | Not started |
| A05 | Multi-provider model interaction | A02 | Not started |
| A06 | Reusable skills and context management | A03, A04 | Not started |
| A07 | Independent evaluation and reflection | A03, A05 | Not started |
| A08 | Multi-agent orchestration and approval gates | A04, A05, A07 | Not started |
| A09 | Reliable long-running workflows | A08 | Not started |
| A10 | Cost, quality and reliability benchmarking | A07, A09 | Not started |
| A11 | Reuse across a second real application | A06, A09 | Not started |

## A00 — AI-native development environment

- **Goal:** Learn to direct existing AI agents from the development environment before engineering a custom agent harness. Terminal use is the initial preference, not a requirement to avoid other interfaces.
- **Start:** Explore a terminal-based coding agent in WSL, initially Codex CLI; consider alternatives such as Claude Code and Aider when useful. Consult current official installation, authentication, subscription and billing documentation. Prefer already-included access where available; do not incur unapproved costs.
- **Experiment 1 — Interactive workflow:** Launch an agent inside a disposable working repository or branch, ask it to inspect the documentation and propose a plan without editing files, then delegate a small approved change. Inspect the diff, run relevant checks and practice reverting the change.
- **Experiment 2 — Persistent context:** Learn how repository instructions (such as AGENTS.md), context selection and reusable skills influence behavior. Create minimal project-specific instructions after learning the tool's conventions; compare results with and without them.
- **Experiment 3 — Permissions and isolation:** Understand sandboxing, tool permissions and approval modes. Demonstrate that a scoped reversible action succeeds and an out-of-scope action is blocked or requires approval. Keep secrets and private files outside the agent's accessible workspace where practical; never grant unrestricted access simply for convenience.
- **Experiment 4 — Programmatic execution:** Investigate non-interactive/headless invocation and structured output where supported. Invoke a small bounded task from the shell, capture its result and exit status, and understand how a script could coordinate it. Respect tool limits and account billing.
- **Further exploration:** Compare alternative CLI or editor-integrated agents, MCP integrations, hooks, skills, subagents and local model workflows as useful. These are exploration directions, not prerequisites for completing A00.
- **Success:** Jayden can launch and direct an agent from WSL, supply repository context, control its permitted actions, inspect and verify its work with Git and tests, undo a reversible edit, and run a bounded non-interactive task. Record actual observations and limitations in one central session log; use the experiment template only for meaningful comparisons.
- **Why first:** Experience existing agent harnesses firsthand so later platform design is grounded in real workflows rather than theoretical abstractions. No paid API access or custom framework is necessary to begin if suitable subscription access is available.

## A01 — Secure model access and cost visibility

- **Start:** Learn the difference between subscription access and API billing, API keys, environment variables and model usage accounting. Choose an initial provider, review official documentation and current pricing, and configure a small approved spending envelope within the initial CAD 50 budget.
- **Build:** A minimal Python program that sends one bounded request, records model, usage and cost (or clearly labeled estimate), and handles missing credentials without exposing them.
- **Success:** A successful request from a local environment; secrets excluded from Git and output; a failed credential case handled safely; expenditure visible. Review staged files before committing.
- **Project connection:** Enables Engineering Explainers E01–E02.

## A02 — Minimal single-agent harness

- **Start:** Extend the first request into a repeatable local runner.
- **Build:** A small interface for model input, instructions, response, execution identifier and sanitized run record; distinguish model failure from task failure.
- **Success:** Run two test tasks from the same harness and reproduce the configuration; show failure handling and a bounded execution path.

## A03 — Structured outputs and validation

- **Build:** Define a small schema for agent output and validate it in code. Handle malformed or incomplete responses with explicit bounded retries or failure.
- **Success:** Valid outputs pass and intentionally malformed outputs fail; a fixture demonstrates both without requiring a paid model call.
- **Project connection:** Structured research briefs and animation specifications.

## A04 — Bounded tool execution

- **Build:** Give an agent one narrowly scoped tool for creating or transforming disposable artifacts. Define allowed inputs, paths, timeouts and failure results. Run generated code only in an isolated environment with restricted filesystem and network access and no provider secrets.
- **Success:** A legitimate tool request succeeds; a request outside the allowed scope is rejected; failed execution is logged and artifacts can be discarded or restored.
- **Project connection:** First controlled animation render. No arbitrary privileged shell access.

## A05 — Multi-provider model interaction

- **Build:** Add a second provider or model family behind a minimal adapter. Normalize task inputs and relevant outputs while retaining provider-specific capabilities and usage metadata.
- **Success:** Both providers complete the same structured task using the shared interface. Record quality, latency and cost differences rather than asserting equivalence. All calls fit an approved budget.

## A06 — Reusable skills and context management

- **Build:** Extract one proven workflow into a versioned skill: purpose, inputs, instructions, tool permissions, expected outputs and checks. Manage task context and artifacts explicitly.
- **Success:** Reuse the skill on two different inputs; demonstrate what context is needed and what can be omitted. Preserve references rather than copying large documents into every call.

## A07 — Independent evaluation and reflection

- **Build:** Compare a no-revision baseline, same-model self-review and independent-model review using a small common test set and explicit rubric. Introduce a bounded revision loop.
- **Success:** Record comparable initial/final quality, cost, iterations and failure cases. Stop on acceptance, budget/iteration limit or escalation. Do not assume independent review always wins or treat reviewer agreement as proof.
- **Project connection:** Technical accuracy and animation correction.

## A08 — Multi-agent orchestration and approval gates

- **Build:** Coordinate specialized roles using explicit handoffs and artifacts. Introduce a research approval checkpoint and an exception/approval mechanism for one-way-door actions.
- **Success:** Multiple models contribute to one task; the workflow pauses at an approval gate, resumes from saved state and reports unresolved reviewer disagreements. Unauthorized tool calls or state transitions fail closed.
- **Project connection:** Research, script, animation and verification pipeline.

## A09 — Reliable long-running workflows

- **Build:** Persist run state, artifact references, configuration and execution outcomes. Add timeouts, bounded retries, checkpoints, cancellation and safe resumption.
- **Success:** Simulate interruption or a tool failure; resume without repeating completed costly steps or duplicating external effects. Show a human-readable trace.

## A10 — Cost, quality and reliability benchmarking

- **Build:** Compare alternatives on representative tasks: model combinations, prompt/skill versions, review depth and tool reliability. Track usage, latency, acceptance rate and known limitations.
- **Success:** Produce a documented, reproducible comparison with uncertainty and failures. Select improvements based on measured tradeoffs, not output volume.

## A11 — Reuse across a second real application

- **Build:** Choose a new application only once one is actually useful (e.g. planning or knowledge linking). Reuse proven capabilities, adapt only what is necessary.
- **Success:** Demonstrate at least one meaningful shared capability without duplicating application-specific code or leaking context across projects.

## Continuing development

Future milestones will come from new application requirements and experimental evidence. This roadmap never needs a final completion date. Keep technical implementation and actual decisions in [Documentation](Documentation/Architecture.md), historical work in [Session-Logs](Session-Logs/Template.md) and controlled evaluations in [Experiments](Experiments/Template.md). Link evidence when marking milestones complete.
