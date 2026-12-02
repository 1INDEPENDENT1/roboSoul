# Robo Soul technology registry

Each technology has one row listing the subgroups where it has been considered. The subgroup codes refer to the [research catalog](README.md). The final column links to dated notes with the original sources and the scope of any checks.

| Technology | Subgroups | Intended use and available evidence | Research notes |
| --- | --- | --- | --- |
| Soar | 01.01 | On Windows, Soar 9.6.5 recovered an event ID from an episode after a process restart. Cue-driven choice remains to be tested. | [Architecture comparison](01-system-foundations/01.01-cognitive-architectures/README.md) |
| pyactr | 01.01 | An upstream paired-associate model uses recalled content to select a response. Source review only. | [Architecture comparison](01-system-foundations/01.01-cognitive-architectures/README.md) |
| PyIBL | 01.01 | An upstream binary-choice model uses outcomes from earlier choices to select later actions. Source review only. | [Architecture comparison](01-system-foundations/01.01-cognitive-architectures/README.md) |
| OpenCV | 02.01, 02.04 | YuNet and SFace are candidates for face detection and recognition, and ORB for matching views of a room. The face recognition review confirmed that a Windows x64 package was available. Matching accuracy on camera recordings still needs evaluation. | [Faces](../docs/face-recognition-research-2026-11-18.md) · [Rooms](../docs/place-recognition-2026-11-30.md) |
| DeepFace | 02.01 | Candidate for comparison with OpenCV on the same recordings. The review covers detector and model selection and the terms for using the weights. | [Face recognition libraries](../docs/face-recognition-research-2026-11-18.md) |
| InsightFace | 02.01 | Alternative candidate. The review records a licensing restriction on the publicly available pretrained models. | [Options and licenses](../docs/face-recognition-research-2026-11-18.md) |
| AprilTag | 02.04, 06.07 | Proposed reference marker for teaching places and labeling evaluation data. The marker would be hidden from the camera images used to evaluate marker-free room recognition. | [Place recognition experiment](../docs/place-recognition-2026-11-30.md) |
| SQLite with FTS5 | 03.02, 03.04 | In the November 18 local check, a text query found a record in an in-memory database. Long-term storage and episode retrieval after a restart still need verification. | [Memory storage and retrieval](../docs/memory-design-2026-11-18.md) |
| OpenRouter | 06.01 | Proposed gateway for the initial model comparison. The review covers capabilities described in the documentation. | [Model platform review](../docs/model-platform-research-2026-11-17.md) |
| LiteLLM | 06.01, 06.05 | The review covers its common provider interface and cost tracking through the proxy. | [Model platform review](../docs/model-platform-research-2026-11-17.md) |
| Pydantic AI | 06.01, 06.03 | Candidate for connecting models and calling tools. | [Integration options](../docs/model-platform-research-2026-11-17.md) |
| LangGraph | 06.02 | Candidate for long-running tasks that need to save and resume their state. | [Orchestration options](../docs/model-platform-research-2026-11-17.md) |
| FastAPI | 06.04 | Proposed for the core API on Windows. The stack and protocol are still open. | [Infrastructure options](../docs/model-platform-research-2026-11-17.md) |
| ROS 2 | 07.02, 07.03 | Source inspection in the separate robot project identified topics and joint-state telemetry. At the time of inspection, head-control commands were still at the specification stage. | [Robot source inspection](../docs/discovery-2026-11-17.md) |
| Gazebo | 07.02, 06.07 | The robot project contains a simulation configuration. Source inspection identified launch files and a telemetry bridge. | [Simulation source inspection](../docs/discovery-2026-11-17.md) |

When a new result is available, link the check in the relevant row and specify which capability it demonstrates. See the [research guide](00-research-management/README.md) for the comparison method.
