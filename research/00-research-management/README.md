# 00. How to conduct research

Start with a question Robo Soul needs to answer and an observable measure of success. For room recognition, count both correct matches and cases where the system confidently identifies an unfamiliar room as familiar. [Example experiment](../../docs/place-recognition-2026-11-30.md)

## Proposed research order

1. **System Foundations.** Look for integrated systems and identify which needs each one can meet together.
2. **Memory & Knowledge and Cognition.** Study how the core could store experience and draw on it when reasoning.
3. **Perception and Individuality.** Examine how the core could acquire observations and how experience could shape its behavior.
4. **AI Infrastructure and Embodiment.** Determine what it takes to connect software components and physical devices.
5. **Synthesis.** Compare coverage, dependencies, limitations, and the amount of custom development required.

Start with solutions that cover a whole research area, then narrow the search to a subgroup. Consider a specialized library when a specific gap remains. If the [registry](../TECHNOLOGY_REGISTRY.md) already lists a technology, update its main research note or link a new experiment that addresses the open question.

## Subgroup research notes

### Proposed workflow for a focused GitHub search

Treat existing candidates as hypotheses. Where a simpler approach could meet
the same success criterion, include it in the comparison. A successful local
availability check is a reason to consider a tool for testing, while adoption
depends on what it contributes to the scenario.

1. Frame one question around a scenario and a success criterion. Read the [project state](../../PROJECT_STATE.md) for constraints and current evidence, then find the relevant scenario in the [roadmap](../../ROADMAP.md) or [synthesis notes](../08-synthesis/README.md). For example, the memory demo uses scripted sightings of two similar mugs. A candidate for storing those sightings can be evaluated before a camera is available.
2. Read the current topic note and the matching rows in the [registry](../TECHNOLOGY_REGISTRY.md). Follow a neighboring topic when its answer could change the choice. For example, perception may return two possible object identities for one sighting. The memory study needs to know whether a candidate can keep both possibilities open.
3. Search GitHub for projects that cover the scenario and can run locally. For each serious candidate, cite the upstream repository and the example, source file, or installation guide that supports the relevant claim. Record the revision reviewed, what runs on the target machine, any required remote services, and what remains untested. Native Windows is preferred for the core. The first memory demo also calls for offline operation.
4. If the search yields no suitable project, record the search terms and why the closest candidates fall short. Suggest the smallest alternative that meets the same criterion and identify what would have to be built. For example, an embedded database might supply persistence while Robo Soul supplies the link between an episode and its source. State which part a local test would need to prove.
5. Keep the comparison and evidence in the topic note. Give the registry a short finding and a link. Update synthesis when a result changes what another area can assume about a shared scenario. End with the next check that would confirm the recommendation or rule it out.

### Files to create as material accumulates

A heading on the research area page is enough for an open question. As material accumulates, give the subgroup its own directory, such as `02-perception/02.01-human-perception/`. Create each file when there is content for it.

| Document | What to record |
| --- | --- |
| `requirements.md` | The Robo Soul scenario and observable success criteria |
| `candidates.md` | Relevant projects, primary sources, and links to the registry |
| `comparison.md` | How the candidates compare on the same task using the same criteria |
| `limitations.md` | Observed limitations, the conditions under which they occur, and possible workarounds |
| `verification.md` | What was tested, the inputs and environment, the result, and the limits of the check |
| `conclusion.md` | Which candidate fits, under what conditions, and which questions remain open |

State the evidence for each assessment. A proposed scenario frames a question, documentation describes advertised capabilities, and a local experiment establishes a result under its test conditions. Record the date, version, inputs, and success criteria so others can reproduce the check. Add significant decisions and findings to the [project journal](../../docs/journal.md) with links to the evidence.

[Research catalog](../README.md)
