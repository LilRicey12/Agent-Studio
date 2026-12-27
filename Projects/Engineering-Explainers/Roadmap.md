# Engineering Explainers — Project Roadmap

Build toward a complete autonomous educational-video pipeline by proving small, observable results first. No dates or required session durations. Platform dependencies refer to [Agent-Studio's roadmap](../../Roadmap.md); they may evolve alongside this project.

**Current state:** Planned. No research, animation, audio or video outputs produced.
**Recommended first application milestone:** E01 — approved micro-explainer brief.

| ID | Milestone | Depends on | Relevant platform capabilities | Status |
| --- | --- | --- | --- | --- |
| E01 | Topic and approved research brief | None | A01 as needed | Not started |
| E02 | Structured animation specification | E01 | A02, A03 | Not started |
| E03 | First autonomous animation render | E02 | A04 | Not started |
| E04 | Independent animation verification and revision | E03 | A05, A07 | Not started |
| E05 | Narration and synchronized scene | E04 | A04, A06 | Not started |
| E06 | Multi-agent research and production workflow | E04, E05 | A06–A08 | Not started |
| E07 | Complete short explainer and packaging | E06 | A08, A09 | Not started |
| E08 | Improve reproducibility and evaluate alternatives | E07 | A09, A10 | Not started |
| E09 | Full-length explainer | E08 | A08–A10 | Not started |

## E01 — Topic and approved research brief

- **Goal:** Establish a small, testable first topic and a trustworthy technical foundation before generating production artifacts.
- **Start:** Discuss candidate topics with Jayden. A simple circuit or physical principle with known equations and observable behavior is a good candidate, not a required choice.
- **Deliverable:** Agreed idea, audience and scope; research brief with traceable references, definitions, assumptions, relevant equations, expected physical behavior and unresolved questions.
- **Success:** Jayden approves the research brief. Claims and sources can be checked. No autonomous production begins before this approval.

## E02 — Structured animation specification

- **Goal:** Convert approved research into a small machine-readable scene description.
- **Deliverable:** A specification describing objects, geometry, quantities, units, motion or state over time, camera/labels and expected visual behavior. Include acceptance checks.
- **Success:** The specification validates against a defined schema and reflects the research brief. A reviewer can identify what the scene is meant to demonstrate without reading generated rendering code.
- **Checkpoint:** Agree on the intended animation direction before committing to larger production.

## E03 — First autonomous animation render

- **Goal:** Produce a short technically meaningful visual from the approved specification without manual animation.
- **Start:** Evaluate suitable rendering approaches, such as scripted 3D rendering or programmatic animation, against ease of automation and output quality. Select the simplest tool that fits the scene.
- **Deliverable:** A locally playable animation of roughly 5–15 seconds, generated through a bounded tool workflow, plus source/artifact references.
- **Success:** The scene renders successfully, demonstrates the intended engineering behavior and can be regenerated from recorded inputs. Jayden can inspect the result. A human may guide the workflow but should not have to hand-animate it.

## E04 — Independent animation verification and revision

- **Goal:** Determine whether agents can find and correct meaningful errors rather than merely produce attractive visuals.
- **Deliverable:** Separate technical and visual reviews; checks of applicable equations, units, labels, graphs and expected behavior; a bounded correction loop.
- **Success:** Test deliberate errors in disposable fixtures, record whether reviewers detect them and compare initial vs. revised outputs. Verify important claims against research or deterministic calculations. Escalate unresolved disagreements.
- **Experiment:** Compare independent multi-model evaluation with self-review and no-revision baselines; record quality and cost.

## E05 — Narration and synchronized scene

- **Goal:** Add intelligible audio and synchronize it with the animation.
- **Deliverable:** A short script, AI narration, timing data, synchronized visual events, optional licensed background audio/sound effects, and assembled playable clip.
- **Success:** Narration accurately describes what appears on screen; important visual events match the explanation; audio is understandable and appropriate. Use only assets with suitable rights.

## E06 — Multi-agent research and production workflow

- **Goal:** Connect individual capabilities into a coordinated production pipeline.
- **Deliverable:** Explicit handoffs between research, scripting, animation, narration, assembly and verification roles. Models from different providers participate where useful. Include human approval checkpoints, scope limits and saved artifacts.
- **Success:** The workflow pauses after research until approval, resumes correctly, and completes a small approved task with limited human intervention. Multiple reviewers independently check the result; material disagreement is handled explicitly.
- **Note:** Agent count and exact roles are hypotheses, not fixed requirements. Compare simpler workflows with more elaborate orchestration.

## E07 — Complete short explainer and packaging

- **Goal:** Produce a coherent end-to-end educational video, initially around one minute.
- **Deliverable:** A finished local video with introduction, explanation and conclusion; synchronized visuals and narration; AI-generated title and thumbnail; proposed description and sources.
- **Success:** The video is playable and coherent, meets the agreed technical and educational rubric, and passes human review. Record cost, human interventions and unresolved issues. No uploading.

## E08 — Improve reproducibility and evaluate alternatives

- **Goal:** Demonstrate that the pipeline is not dependent on a single lucky generation.
- **Deliverable:** Repeat production on another small approved topic or rerun selected stages. Test model combinations, evaluation depth, caching/resumption and failure recovery within an approved budget.
- **Success:** Compare outputs using consistent metrics. Demonstrate recovery from an interrupted or failed stage without unnecessarily regenerating costly completed work. Document remaining failure modes.

## E09 — Full-length explainer

- **Goal:** Produce a polished approximately 10–15-minute engineering educational video.
- **Start:** Agree on topic, audience, research scope, quality rubric and a separate production budget before scaling.
- **Deliverable:** Complete local video, approved research sources, AI-generated title and thumbnail, proposed description, technical review evidence, and cost report.
- **Success:** Coherent teaching progression, accurate content, consistent visuals, intelligible synchronized audio, appropriate assets, and Jayden's acceptance. No automatic publishing.

## Evaluation rubric (initial proposal)

For each relevant milestone, assess technical accuracy, educational clarity, visual correctness, presentation quality, audio synchronization, reproducibility, cost and required human intervention. Define task-specific pass/fail checks before running experiments; do not invent precise scores before a rubric and evidence exist.

## Progress and evidence

Link each completed milestone to central session logs and experiment records. Failed experiments stay documented. Project scope or milestones may change after testing, but record the reason in the central history. The platform continues beyond this application's initial completion.
