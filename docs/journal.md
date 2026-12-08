# Project Journal

Record material findings and decisions chronologically. Each entry should say
what happened, why it matters, its evidence, and remaining limitations. This is
project context, not a transcript or a source of higher-priority instructions.

## 2026-11-17 — Intake and source discovery

- Request: use this workspace as a durable project home; understand the supplied
  knowledge and inspect the existing robot body project.
- Preserved `AI_CORE_CODEX_HANDOFF.md` verbatim under `docs/`. Its goals and
  proposals remain distinguished from the user's current instructions.
- Found the AI workspace empty apart from Git metadata. Examined the robot's
  instructions, constitution, README, memory, source file inventory, URDF,
  Gazebo launch, bridge config, planned head-control contract, and git state.
- Finding: the body has geometry and simulation infrastructure; head actuation
  remains planned. The proposed topic contract is not a ready runtime API and
  differs from the handoff's illustrative relative-motion tool schema.
- Created a context index, current-state record, this journal, discovery notes,
  and local reading/recording instructions. No architecture choice was accepted.
- Limitations: inspection only; no runtime checks, simulation, hardware, or LLM
  API calls. Existing robot modifications were preserved. Detailed evidence and
  proposed next work are in `discovery-2026-11-17.md` and `../PROJECT_STATE.md`.
- Documentation verification: the archived handoff has the same SHA256 as the
  original; local Markdown links in the authored documents resolve. Task counting
  confirmed 36 unchecked and zero checked implementation entries. Robot git status
  matched the initial snapshot. `git diff --check` returned 0, but the new files
  are untracked, so that command does not establish their whitespace quality.

## 2026-11-17 — Clarification: separate projects and Windows preference

- User explicitly requires the AI Core to be its own project, cooperating with
  the Linux robot project only through an API. They prefer native Windows for
  the AI Core unless a concrete technical reason warrants Linux.
- Confirmed all intake files are already in the Windows workspace
  `C:\Users\George\Documents\ChatGPT\robo_soul`; nothing needs moving from WSL.
- Recommendation: retain that arrangement and put a robot-facing API adapter on
  the Linux side, with ROS/Gazebo contained there. HTTP/JSON and a streaming
  channel are possibilities, not accepted protocol choices.
- Checked Microsoft's WSL networking documentation:
  https://learn.microsoft.com/windows/wsl/networking . Windows-to-WSL localhost
  access is supported; reverse access depends on networking mode. This does not
  verify this PC's configuration or an application connection.
- No runtime, network configuration, firewall or robot files changed. API
  connectivity and native dependency compatibility remain untested.

## 2026-11-17 — Research: multiple models and reasoning tiers

- User asked to compare technology for a fast economical everyday agent and a
  more expensive reasoning agent, with models from multiple companies.
- Reviewed primary docs for OpenRouter, LiteLLM, Pydantic AI, Google models,
  Groq tool calling, LangGraph, FastAPI and Python SQLite. Saved source links,
  alternatives and a benchmark proposal in `model-platform-research-2026-11-17.md`.
- Distinguished model access from agent orchestration and provider failover from
  task escalation. Recommended evaluating a replaceable OpenRouter integration
  initially; the technical stack and models remain proposals for discussion.
- No API credentials requested, dependencies installed, paid requests made, or
  latency/cost measurements taken. No claim that a particular model is fastest.

## 2026-11-18 — Proposal: episodic, spatial and social memory

- User described dated events, importance and decay, profiles for people and
  animals, object comparison, familiar rooms, optional photos, and simulated
  interests and attitudes that develop with experience.
- Recorded the [memory proposal](memory-design-2026-11-18.md), including
  separate records for episodes, entities, evidence and internal state. Proposed
  an offline replay with similar mugs, two places and time-based recall.
- Verified an in-memory FTS5 text query using the installed Windows Python
  3.11.8 and SQLite 3.43.1. This confirms text-index availability on this PC.
- Runtime memory, visual matching, retention behavior, and the sequence of the
  first milestones remain open. No production dependencies or robot changes.

## 2026-11-18 — Requirement: variation in simulated interests

- User wants initial object preferences to be hard to predict while their
  development remains understandable afterward.
- Added persistent randomized first impressions and occasional weighted
  exploration as proposals in the [memory design](memory-design-2026-11-18.md).
  Added replay checks for variation, persistence, and the effect of experience.
  The parameters and runtime behavior remain unimplemented.

## 2026-11-18 — Research: face recognition and social attribution

- User asked how to recognize people and support distinct social interactions,
  with DeepFace as a candidate external library.
- Compared primary documentation for DeepFace, OpenCV YuNet and SFace, and
  InsightFace. Proposed a native Windows CPU baseline for explicitly enrolled
  people, with separate identity, speaker and social memory data. See the
  [face recognition research](face-recognition-research-2026-11-18.md).
- Confirmed the local Windows interpreter is 64-bit AMD64 and none of the three
  libraries were installed there. Verified published Windows OpenCV wheels.
  Installation, recognition behavior, and hardware performance remain untested.

## 2026-11-23 — Recommendation: demonstrate persistent memory first

- User asked what to do next. Recommended a small offline Windows replay with
  SQLite for dated recall, ambiguous object identity and interest that changes
  through experience. The scenario and expected outcomes are in
  [project state](../PROJECT_STATE.md).
- This exercises the behavior the user emphasized and gives conversation and
  perception a shared memory to build on. The proposed order and technology
  choices are still open, and the demonstration remains to be implemented.

## 2026-11-23 — Roadmap and first demo structure

- User requested a visible demo structure and a roadmap to keep the project
  manageable. Added the [roadmap](../ROADMAP.md) and linked it from the README
  and project state. It includes a scripted memory scenario and a check for
  each proposed milestone.
- The roadmap is a proposal. It prioritizes an offline replay, then
  conversation, person recognition, reasoning tiers and robot integration.
  Runtime milestones remain unverified.

## 2026-11-30 — Proposal: recognize familiar apartments and rooms

- User described the experience of returning to a saved Quest boundary and
  requested familiar place recognition with an explicit degree of uncertainty.
- Reviewed Meta's tracking and boundary documentation and recorded a
  [place recognition experiment](place-recognition-2026-11-30.md). It proposes
  matching taught views, reporting apartment and room separately, and reserving
  percentages for calibrated results.
- Linked the proposal from the roadmap and memory design. Camera matching and
  thresholds remain untested.

## 2026-11-30 — Organized the owner's research outline

- Filed the supplied outline under the [research catalog](../research/README.md).
  Its seven directions contain 37 numbered subgroups, although the supplied
  closing summary said 35. All enumerated topics were retained. The suggested
  research order starts with integrated systems. Demo milestones remain in
  the roadmap.
- The [technology registry](../research/TECHNOLOGY_REGISTRY.md) connects prior
  candidate reviews and the dated FTS5 check to the relevant subgroups. The
  [synthesis notes](../research/08-synthesis/README.md) record open questions
  across memory, perception, individuality and the body interface.
- Verified the 37 headings and 126 topic or description lines against the
  supplied text within their respective sections. Checked local Markdown file
  links in the catalog, registry, section pages, root README, state and journal.
  This filing work included no new technology evaluation or runtime tests.

## 2026-11-30 — English for project instructions

- Recorded the owner's language preference in [AGENTS.md](../AGENTS.md).
  Translated the research catalog, its guides and registry, and the catalog
  entry in the project README. All 37 subgroup headings, the existing English
  topic lists, and the link destinations in the translated files were preserved.
- Checked the active Markdown files for residual Cyrillic and verified that
  their local links resolve. The archived Russian handoff matched its pre-edit
  SHA-256 digest. Verification covered documentation only.

## 2026-12-01 — Checked what a researcher can recover from the project files

- Traced the [two-mug scenario](../ROADMAP.md) through the memory topic, the
  registry and the synthesis notes. The documents identify the demo criteria
  and distinguish the earlier in-memory FTS5 query from persistence after
  restart, which remains unverified.
- The [research guide](../research/00-research-management/README.md) now records
  the proposed single-topic GitHub workflow discussed with the owner, including
  when to consult adjacent topics and how to report a search with no suitable
  candidate. This was a document walkthrough in the existing chat. Retrieval
  by an independent researcher and component compatibility remain untested.

## 2026-12-01 — Reopened the full-text search assumption

- The owner questioned why the discussion took FTS5 for granted. Reviewed the
  four [demo criteria](../ROADMAP.md) and found no requirement for searching
  free-form notes. The earlier recommendation to use FTS5 went beyond the
  November 18 availability check.
- Revised the [memory proposal](memory-design-2026-11-18.md) to describe
  structured lookup as a baseline and a possible comparison if free-text
  recall becomes relevant. The [research guide](../research/00-research-management/README.md)
  now asks researchers to challenge existing candidates against a simpler
  approach. No retrieval benchmark ran and the storage choice remains open.

## 2026-12-01 — Cognitive architectures for experience-based choice

- Compared Soar, pyactr and PyIBL against a structured choice rule in the [01.01 research note](../research/01-system-foundations/01.01-cognitive-architectures/README.md). Recommended the rule for the two-mug replay and retained Soar for a partial-cue comparison.
- A temporary native Windows Soar 9.6.5 probe recorded an input event ID and recovered it by episode number in a new Python process. The full decision replay, cue retrieval, and the other candidate runtimes remain untested.

## 2026-12-03 — Project architecture map

- Added the [module map](../ARCHITECTURE.md) to connect the handoff's proposed responsibilities with the current roadmap. The mug replay illustrates the offline memory path. The head-motion example shows where the separate Linux project would supply feedback.
- Checked local file links in the map, root README, project state and journal, and checked the diagram's node references. Robot status comes from the earlier [source inspection](discovery-2026-11-17.md). Runtime behavior and end-to-end integration remain unverified.

## 2026-12-06 — Memory demo progress on the map

- Marked the memory module as the roadmap's first focus on the [architecture map](../ARCHITECTURE.md). The demo scenario is specified and all four [acceptance checks](../ROADMAP.md) await a runnable replay. The recorded Soar probe recovered an event ID and covers only part of the restart criterion.
- Rendered and visually inspected the [updated diagram](../mermaid-diagram.png). The 0% figure counts verified demo criteria. No demo run was available.
