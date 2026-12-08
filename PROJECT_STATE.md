# Robo Soul — Project State

Updated: 2026-12-06 (Europe/Moscow)

## Direction

The user wants a lasting project home with plans, diagrams, files, and journals
instead of keeping project knowledge only in chats. They supplied the AI Core
handoff and authorized inspection of the existing robot workspace.

The handoff records a vision of a portable AI core with durable memory,
multi-model routing, tools, perception, simulated internal states, initiative,
and controlled skill development. These are historical goals, not implemented
capabilities or approval of every architectural proposal in that document.

## Observed here

- At intake this directory contained only `.git`, with no commits or product files.
- Initial context documents and a verbatim copy of the supplied handoff have now
  been saved. No product implementation has begun.
- No language, framework, provider, database, or transport has been selected.
- The user explicitly requires the AI Core and robot to be separate projects
  cooperating only through an API. Shared files/imports or direct ROS coupling
  are not the intended runtime integration.
- The user's preferred AI Core development host is native Windows, using this
  existing workspace. Linux remains an option if a concrete dependency requires
  it; no such blocker has been identified during this intake.
- The API protocol, runtime stack and deployment details remain undecided.

## Existing body project: source inspection

Location: `/home/george/robot_ws` in WSL Ubuntu-24.04.

- `src/robot_description` is the only current local ROS package.
- The URDF defines a spherical head, fixed track envelopes, and a passive
  `head_pitch_joint`; its limits are ±0.610865 rad, effort 0.5, velocity 1.0.
  These are model parameters, not measured hardware specifications.
- Launch/config sources set up Gazebo, model spawning, joint-state bridging,
  simulation clock, and robot state publisher. No head actuator is present in
  the inspected model/launch sources.
- `specs/001-head-control/` contains a specification, plan, contract and tasks.
  All 36 task entries are unchecked. The proposed public pitch interface is
  topic-based, upward-positive and in radians; it is not implemented yet.
- The robot journal's latest entry (2026-11-16) records unresolved verification
  design issues: settling peaks can mask induced body motion, clock-reset policy
  needs alignment, and observation phase endpoints need clarification. This
  intake did not independently re-audit those issues.
- Robot git status already showed modified `AGENTS.md`, untracked `memory.md`,
  and untracked `specs/001-head-control/`. They were left untouched.

## Verification limits

Repository files and git state were inspected. No build, robot tests, Gazebo,
hardware, paid model calls, or provider availability checks ran. Historical
passing checks in robot documentation are not fresh results from this session.

## Proposed next step — not an accepted implementation plan

Start with the [roadmap and demo structure](ROADMAP.md) for the visible
milestone sequence and the first demo's completion criteria. The offline memory
demo is at the design stage, with 0 of its 4 acceptance checks verified.

The [research guide](research/00-research-management/README.md) proposes how
to investigate one scenario on GitHub and share findings across topics.
Earlier work compared model access and orchestration options. See
[model platform research](docs/model-platform-research-2026-11-17.md).
OpenRouter for initial experiments, a Python/FastAPI core, Pydantic AI integration
and SQLite are recommendations only; no provider/model benchmark has run.

The user wants dated episodic memory, typed profiles for people, animals,
objects and places, similarity search, selected visual evidence, importance
and decay, and simulated interests that change through experience. Object
preferences should be somewhat unpredictable and explainable in hindsight. See the
[memory proposal](docs/memory-design-2026-11-18.md). Local in-memory FTS5 search
worked on Windows Python. The memory system remains to be implemented.

Local face recognition for known people is under consideration. OpenCV YuNet
and SFace are the proposed baseline, with DeepFace for comparison. See the
[face recognition research](docs/face-recognition-research-2026-11-18.md).
Camera recognition and social attribution remain untested.

The user wants Quest-style recognition of previously visited apartments and
rooms, including tentative guesses. The [place recognition proposal](docs/place-recognition-2026-11-30.md)
uses taught room views and separate apartment and room estimates. It is a later
perception experiment and remains untested.

Recommended first demonstration: an offline memory replay in a small Windows
Python CLI with SQLite. Replay dated observations of two similar mugs and a
shared interaction with a fictional person. Restart the app, recall the earlier
event with its source, and explain how the interaction changed an object's
interest score. Check that an ambiguous sighting preserves both object IDs and
that replaying the same event does not count it twice. See the
[memory proposal](docs/memory-design-2026-11-18.md) for the broader design.

Once this works, a model can read the same memory to hold a conversation, and
the camera and the [robot command loop](docs/discovery-2026-11-17.md) can be
evaluated separately. This order is a recommendation awaiting selection.

The [cognitive architecture review](research/01-system-foundations/01.01-cognitive-architectures/README.md)
recommends a structured choice rule for the mug demo. Soar 9.6.5 recovered an
event ID after a Windows process restart. Cue-driven choice remains untested.

The real robot connection depends on its controller and feedback contract becoming
implemented and verified. It does not block an offline core experiment.

## Context

- [Project architecture map](ARCHITECTURE.md) — proposed module responsibilities, data flow and the robot API boundary.
- [Research catalog](research/README.md) — the owner's seven research areas and
  37 enumerated subgroups, with a [technology registry](research/TECHNOLOGY_REGISTRY.md)
  linking prior findings. The suggested survey starts with system foundations.
  The implementation demo sequence is tracked in the roadmap.
- [Original handoff](docs/AI_CORE_CODEX_HANDOFF.md)
- [Discovery and proposed experiment](docs/discovery-2026-11-17.md)
- [Journal](docs/journal.md)
