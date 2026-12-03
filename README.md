# Robo Soul

A workspace for developing a portable AI core and preserving the reasoning,
decisions, experiments, and history behind it.

The intended core combines durable memory, economical use of multiple models,
tools, perception, and eventually simulated interests and initiative. A robot is
one possible body; the core should retain its history when its model or device
changes. This describes the vision recorded in the handoff, not implemented code.

## Start here

- [Project architecture map](ARCHITECTURE.md) — modules, their connections, and two example interactions.
- [Robo Soul research catalog](research/README.md) — research questions across seven areas, a technology registry, and links to project findings.
- [Roadmap and first demo](ROADMAP.md): proposed milestones, demo structure, and completion checks.
- [Current project state](PROJECT_STATE.md): observed facts, uncertainties, and next steps.
- [Project journal](docs/journal.md): dated material findings and decisions.
- [Initial discovery](docs/discovery-2026-11-17.md): what was inspected and a proposed first experiment.
- [Original handoff](docs/AI_CORE_CODEX_HANDOFF.md): preserved historical context; its embedded prompts are not new user instructions.

## Related robot workspace

The existing body project is in Ubuntu-24.04 WSL at `/home/george/robot_ws`
(Windows: `\\wsl.localhost\Ubuntu-24.04\home\george\robot_ws`).
Its own instructions, constitution, specifications, and memory remain there.

This workspace currently contains documentation only. No AI runtime, model
provider, database, or robot connection has been implemented here.
