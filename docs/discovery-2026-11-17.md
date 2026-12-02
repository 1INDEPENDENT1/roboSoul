# Initial Discovery — 2026-11-17

## Understanding the ambition

The handoff describes continuity: a system that remembers experience, chooses
appropriate reasoning resources, acts through tools, and can acquire preferences
and skills while changing models or bodies. It does not describe training a new
foundation model. The user additionally wants the development process itself to
have a durable history through files, plans, diagrams, and journals.

These are two separate kinds of memory: the project records we maintain while
building, and the runtime memory the future AI will use. Creating the former
does not implement the latter.

## Evidence inspected

All robot paths below are relative to `/home/george/robot_ws` in Ubuntu-24.04 WSL.

| Evidence | What it establishes |
| --- | --- |
| `AGENTS.md`, `.specify/memory/constitution.md` | Existing robot workflow and simulation/interface principles |
| `README.md`, `memory.md` | Product concept, documented past checks, head-control planning history |
| `src/` file inventory | One local package: `robot_description`; no `robot_head` implementation |
| `src/robot_description/urdf/robot.urdf` | Fixed tracks, spherical head, passive pitch joint, model limits |
| `src/robot_description/launch/gazebo.launch.py` | Gazebo launch, spawning, state publisher and bridge setup |
| `src/robot_description/config/bridge.yaml` | Clock and joint-state telemetry bridges; no command bridge |
| `specs/001-head-control/contracts/ros-interfaces.md` | Explicitly planned target/actual/accepted topic contract |
| `specs/001-head-control/tasks.md` | Implementation work remains unchecked |
| `git status --short`, `git log -3 --oneline` | Existing robot changes; latest commit `f742a48` |

No runtime behavior was verified in this intake. The robot journal's latest
analysis lists unresolved head-control verification questions; those are recorded
as historical findings rather than freshly diagnosed defects.

## Integration implication

The handoff illustrates `head.move_relative` with degree deltas and correlated
command results. The planned robot interface instead takes absolute upward-positive
radian targets and exposes topic feedback, with one target source and no completion
acknowledgement or cancellation protocol. An eventual adapter must explicitly
resolve these differences. A topic publication alone cannot prove completed motion.
The core need not wait for that work to test a fake device.

## Candidate first demonstration

This is a proposal for discussion, not an approved design or implementation plan.

Input: a request to look upward. A deterministic fake model returns a declared
tool request. The core validates and dispatches it to a fake device, records the
outcome, and reports that outcome as simulated.

Proposed acceptance criteria:

- One task identifier links input, tool request, result and audit entry.
- A valid command reaches the fake device exactly once; replay of the same
  command identifier does not apply it again.
- Unknown tools, malformed/non-finite arguments and values outside declared fake
  device limits produce explicit failures without executing a device action.
- A fake device failure or timeout cannot produce a success claim.
- The entire demonstration and its tests use no network, paid model or ROS runtime.

The fake limits would be test fixtures, never claimed as physical hardware limits.
Durable memory could be the next increment: record an event with provenance,
restart, retrieve it, correct it, and delete it. A real model would follow the
verified loop; a robot connection would follow verified robot control.

## Decisions still open

The user has not yet selected the first demonstration or a technical stack in
this conversation. Python, a modular monolith, SQLite, separate codebases, and
specific tool/API formats in the handoff remain proposals. No provider pricing
or technology-version research was necessary for this source-only intake.
