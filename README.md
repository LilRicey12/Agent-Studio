# Agent-Studio

A long-term agent engineering platform for experimenting with AI autonomy, multi-model collaboration, tool use, evaluation and reliable orchestration. Develop reusable capabilities through real projects rather than building a theoretical universal framework.

## Where to start

- [Vision.md](Vision.md) — purpose, learning objectives, autonomy philosophy, budget and engineering principles.
- [Roadmap.md](Roadmap.md) — platform capability milestones and recommended next step.
- [Engineering Explainers](Projects/Engineering-Explainers/README.md) — first application: research and autonomous educational-video production.
- [Engineering Explainers roadmap](Projects/Engineering-Explainers/Roadmap.md) — application milestones and success criteria.
- [Architecture.md](Documentation/Architecture.md) — initial logical boundaries, subject to experimentation.
- [Session log template](Session-Logs/Template.md) and [experiment template](Experiments/Template.md) — centralized development history.

## How we work

1. Identify a real application need or a useful experiment from either roadmap.
2. Agree on scope, success criteria, tools and spending limits before execution.
3. Delegate implementation and repetitive administration to AI; Jayden directs architecture and evaluates results.
4. Test, inspect evidence, document failures and revise as appropriate.
5. Create one central session log at the end of a development session. Record controlled experiments separately and cross-link relevant project milestones rather than duplicating documentation.
6. Propose repository changes on separate branches and pull requests; do not merge without explicit approval.

Reversible, scoped actions may be highly autonomous. Irreversible or consequential actions require explicit approval. Read [Vision.md](Vision.md) before granting new access.

## Current state

Documentation foundations only. No model access, agent harness, tools or video generation implemented. Initial experimental API budget is approximately CAD 50, separate from the ChatGPT subscription; individual experiments must stay within agreed limits.

Recommended next step: A00 — AI-native development environment. Learn to direct existing terminal-based or editor-integrated agents in WSL, inspect their work and control permissions before building a custom harness. A01 introduces direct API access and cost tracking afterward. Choose an initial micro-explainer topic in parallel when useful.

This repository is public. Keep secrets, private inputs and sensitive run data local; inspect changes before committing. The ignore file is a safeguard, not a guarantee.
