# How Robo Soul fits together

Robo Soul is intended to remember experiences across conversations, models and bodies. The AI Core owns those memories, its developing interests and the choice of what to do next. A separate robot project owns movement and sensor feedback. The owner requires the two projects to communicate only through an API.

**6 December 2026 · Memory and entity profiles · Design stage.** The two-mug demo is specified. **0 of 4 acceptance checks verified (0%)**. The first check is to restart the program and recall yesterday’s game with its date, room, mug and source. [Demo criteria](ROADMAP.md#milestone-1--the-memory-demo)

The boxes below group proposed responsibilities. Their code boundaries, technology choices and API protocol are open. The Linux model and simulation setup were observed in the earlier [robot source inspection](docs/discovery-2026-11-17.md).

## Follow one interaction

```mermaid
flowchart TD
    U["Person or scripted demo"] -->|request or observation| E["Event intake"]
    P["Perception"] -->|observation and possible identities| E
    E -->|dated event| O["Orchestrator and current task"]
    O -->|record experience or ask for recall| M["Memory and entity profiles<br/>Current focus · design stage<br/>Demo checks verified · 0/4 (0%)"]
    M -->|distinct experience| I["Interests and attitudes"]
    M -->|episodes and evidence| C["Context builder"]
    I -->|current preferences| C
    O -->|task and goal| C
    C --> D["Reasoning and action selection"]
    D -->|reply or proposed action| O
    O -->|answer| U
    O -->|requested action| T["Tool registry and policy checks"]
    T -->|result or failure| O
    T -->|authorized command| A["Robot API and Linux adapter"]
    A -->|feedback| T
    A -->|sensor observations| P
    A <-->|commands and measured state| B["Robot controller and body"]
    style M fill:#fff0bd,stroke:#946200,stroke-width:3px,color:#332100
```

An arrow shows what one component supplies to another. A conversation can end with an answer. A physical action takes the longer route through tool checks and the robot API, and its result comes back to the same task.

## Module guide

| Module | What it does | What it exchanges |
| --- | --- | --- |
| User interface and offline replay | Accept a person's request or replay a dated fictional observation. The proposed first interface is a small Windows CLI. | Send input to event intake and show answers from the orchestrator. |
| Perception and recognition | Interpret images, sound or sensor readings. Proposed experiments cover enrolled people, similar objects, and separate estimates for familiar apartments and rooms. | Compare observations with known profiles or taught views. Send candidate identities, evidence and uncertainty to intake. |
| Event intake | Normalize messages, observations and scheduled events. Keep source, occurrence time and event ID so a replay can be recognized. | Hand the event to the orchestrator. Memory uses its ID to avoid double-counting. |
| Orchestrator and task state | Track the current goal, pending steps and results. Decide when to recall, request a decision, run a tool or finish. | Connect intake, memory, reasoning, tools and the reply to the user. |
| Memory service and durable storage | Keep dated episodes, stable profiles for people, animals, objects and places, attributable claims, and selected supporting evidence. Handle recall, correction and retention. | Write observations and outcomes. Return relevant episodes, entity IDs and sources to context building. SQLite is a candidate store. |
| Internal state and individuality | Track simulated curiosity, familiarity, preferences and attitudes. Preserve a first impression and the experiences that changed it. | Read distinct interactions from memory, persist the changes and supply preferences when choosing what to attend to. |
| Context builder | Assemble the goal, applicable instructions, relevant memories, internal state and available tools for one decision. | Read from task state, memory and the tool registry. Pass the selected context to reasoning. |
| Model router and budget manager | Choose a rule, an everyday model or deeper reasoning according to task demands and budget. | Send model requests through the gateway. Use reported usage and outcomes when deciding whether to escalate. |
| Model gateway | Give the core a common way to call different providers and handle call failures. | Return model output, latency and usage to the reasoning loop and audit records. |
| Agent or planner | Use the selected reasoning path to produce an answer, ask for more evidence or propose a tool call. | Return a decision to the orchestrator. Both model tiers draw on the same core memory. |
| Tool registry and policy checks | Describe available capabilities, validate arguments and check authority before dispatch. Later digital tools could use the same path. | Expose tool descriptions to the context builder. Route allowed calls to memory, a digital tool or a device and return outcomes. |
| Reflection and initiative | Revisit an unresolved question or goal when a scheduled review is due. | Read prior episodes and goals. Submit a new event through intake so the normal decision and permission checks apply. |
| Skill development | Turn a successful sequence into a candidate reusable procedure. The handoff proposes review and testing before adoption. | Use recorded outcomes as evidence. Make accepted procedures available for later planning. |
| Audit and telemetry | Record why a route was chosen, which tool ran, what it returned, and the time and model usage involved. | Receive correlated events from the orchestrator, gateway and tools so a decision or failure can be traced. |
| Robot API and device adapter | Translate a core capability request into the Linux robot's control interface. A fake device is proposed for exercising the exchange first. | Carry commands toward the body and return observed state, errors and sensor events to the core. |
| Robot description, simulation and control | The inspected Linux package defines geometry and a passive head joint. Its launch and bridge files configure Gazebo, model spawning, joint-state reporting and simulation time. Head actuation is specified as future work. | The planned controller would receive a pitch target and expose feedback to the adapter. Reporting completed motion requires evidence from the body. |

## Why these connections matter

**Yesterday's mug.** In the first proposed demo, a scripted event says that a fictional person played a game with Robo Soul and a chipped blue mug in the study. Memory links the event to the person, mug and room. Internal state records how the game changed interest in that mug. Today's kitchen sighting could match either of two mugs, so both object IDs survive. After a restart, a query should recover yesterday's game and the reason for the preference. Replaying the same event should leave both the episode count and interest unchanged. This path can run offline with scripted observations and structured lookups. [First demo and acceptance checks](ROADMAP.md) · [Memory design](docs/memory-design-2026-11-18.md)

**“Look up.”** In the proposed robot loop, the planner requests movement, the registry checks the request, and the Linux adapter translates it into a target the body understands. The robot specification describes absolute pitch in radians. A reply claiming that the head moved needs observed feedback. The earlier inspection found a passive joint and telemetry configuration. The command adapter, actuator and end-to-end feedback loop still need implementation and verification. [Robot inspection and contract differences](docs/discovery-2026-11-17.md)

## Where to go deeper

- For the original component names and the longer-term ideas about reflection, skills and tools, see the [historical handoff, sections 4–12](docs/AI_CORE_CODEX_HANDOFF.md).
- For shared memory across models and perception experiments, see [model routing](docs/model-platform-research-2026-11-17.md), [recognizing people](docs/face-recognition-research-2026-11-18.md) and [recognizing places](docs/place-recognition-2026-11-30.md).
- For the seven research areas and their 37 subgroups, see the [research catalog](research/README.md). Several areas contribute to one module. For example, recognizing yesterday's mug draws on perception, memory and individuality.
