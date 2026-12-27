# Engineering Explainers

**Status:** Planned — first Agent-Studio application.
**Objective:** Engineer a multi-model, AI-driven production workflow that turns an approved engineering topic and research package into technically accurate, engaging educational videos.

The project is a practical test of agent engineering, not an obligation to become a YouTuber or learn manual video production. Agents should perform as much research, creative production, administration and quality assurance as is practical within the approved scope. Jayden directs the project and approves important decisions.

## Workflow and human checkpoints

| Phase | Expected output | Approval |
| --- | --- | --- |
| Initial idea | Topic, target audience, learning objective and scope | Jayden confirms the direction |
| Research | Evidence-backed research brief, equations, assumptions, references and unresolved questions | Jayden approves the research before autonomous production |
| Production planning | Script, storyboard, animation specifications and proposed production approach | Checkpoint for script/visual direction as appropriate |
| Production | Generated animations, narration, audio, assembled scenes and draft video | Agents work autonomously within approved tools, scope and budget; escalate exceptions |
| Independent verification | Multiple reviewers' findings, deterministic checks where possible, revisions and unresolved issues | Escalate material uncertainty; Jayden reviews the finished result |
| Delivery | Final local video file, AI-generated title and thumbnail, and a proposed description/source list | Human acceptance; no automatic upload or publication |

Research approval is mandatory before agents work freely on production. The precise number of later checkpoints may evolve. Do not treat research approval as permission for unlimited expenditure, publication, credential access or other one-way-door actions.

## Functional requirements

- Support research with traceable references and clear distinction between sourced facts, assumptions and generated explanations.
- Use multiple independent agents or models to verify technical claims, equations, visual consistency and educational clarity. Record disagreements and resolve with evidence or human escalation; consensus alone is not verification.
- Produce appealing engineering visuals. Initial preference: polished 3D animations of physical systems or circuits, with current/field/motion indicators, labels, graphs and synchronized explanations as appropriate. Visual style is adaptable, not a rigid constraint.
- Generate narration and, where appropriate, background music and sound effects. Use assets and voices with suitable rights; prioritize intelligibility.
- Assemble and synchronize scenes and audio, generate a suitable title and thumbnail, and export a playable local video.
- Begin with very short demonstrations, progress to a complete short explainer, then target approximately 10–15 minutes for a full-length educational video.
- Maintain observable execution logs, bounded revisions, budget accounting and reproducible artifact references.

## Scope boundaries

- No automatic YouTube uploads or publication in the initial project. Publication is a separate human decision.
- No requirement that a human manually animate scenes or edit video to make the pipeline work. Human review and intentional intervention remain valid.
- No specific rendering engine, model provider, voice service or agent framework has been selected.
- Do not claim factual accuracy or project completion without evidence.
- Do not commit private source material, secrets or bulky generated video files to the public repository by default.

## Completion criteria

The initial application is complete when it can take an agreed topic through research and human checkpoints, produce an approximately 10–15-minute local educational video with synchronized visuals and audio, verify technical claims through multiple reviewers and deterministic checks where applicable, deliver a title and thumbnail, and report actual or estimated cost and known limitations. Jayden accepts the result using the agreed rubric. Quality and repeatability can continue improving after this milestone.

## Documentation

- [Project roadmap](Roadmap.md) tracks application-specific milestones.
- [Platform roadmap](../../Roadmap.md) tracks reusable capabilities.
- All development sessions belong in [central Session-Logs](../../Session-Logs/Template.md).
- All controlled experiments belong in [central Experiments](../../Experiments/Template.md).

Link to relevant records from this project rather than maintaining duplicate logs or experiment reports.
