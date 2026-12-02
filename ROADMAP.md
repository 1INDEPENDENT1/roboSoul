# Robo Soul roadmap

Updated 2026-11-30. Proposed order for building the Windows AI Core and
connecting it to the separate Linux robot project when the interface is ready.

**Start with Milestone 1.** Use the [project state](PROJECT_STATE.md) to see
what is actually implemented and the [journal](docs/journal.md) to recover the
reason for a decision. Revisit the order after each working demonstration.

## Roadmap diagram

```mermaid
flowchart TD
    M1["1. Start here: Offline memory demo"] --> M2["2. Conversation with memory"]
    M2 --> M3["3. Recognize familiar people"]
    M2 --> M4["4. Fast and deep reasoning"]
    M1 --> FAKE["Test commands with a fake robot"]
    FAKE --> M5["5. Connect Windows and Linux through the API"]
    BODY["Linux project: Verify head control and feedback"] --> M5
```

The memory demo is the first focus. After that, conversation and the fake robot
test can advance independently. The real robot connection needs both the fake
robot check and verified Linux head control.

## Milestone 1 — The memory demo

Yesterday, a fictional person played a game with Robo Soul using a chipped blue
mug in the study. Today, Robo Soul receives a scripted observation of a similar
mug in the kitchen. Close and reopen the program, then ask what happened
yesterday, whether the mugs are the same, and why the first mug became more
interesting.

```mermaid
flowchart LR
    A[Scripted observations] --> B[Record episodes and object IDs]
    B --> C[Update interest from experience]
    B --> D[(Local SQLite memory)]
    C --> D
    D --> E[Reopen demo and recall]
```

The first version can be a small Windows Python CLI. Scripted observations feed
the memory logic and the CLI prints structured results. The example below shows
what those results should communicate.

> **Recall:** Yesterday in the study I played a game with the chipped blue mug.
> Source: yesterday's game event.  
> **Identity:** Today's kitchen mug looks similar. The match is uncertain.  
> **Interest:** A first impression drew my attention to the study mug. Playing
> the game increased my interest in it.

The milestone is done when a repeatable run shows all four behaviors:

1. After a real process restart, retrieve the original episode with its date,
   room, object and source. Use the event's occurrence date even if it arrives late.
2. Keep the two known object records distinct when a sighting could match either.
3. Save the randomized first impression and the later, explainable interest
   adjustment. The same seed and event sequence reproduce the test result.
4. Replaying the same event ID leaves the episode count and interest unchanged.

This demo uses fictional data and runs offline. The broader memory design
includes subjects for later stages, such as photo retention, search ranking and
social attitudes. [Memory design](docs/memory-design-2026-11-18.md)

## Milestones after the demo

| Stage | What you can see or try | Evidence to move forward |
| --- | --- | --- |
| 2. Conversation with memory | Ask one model about yesterday's game and continue from the saved experience. | Answers use the correct episode and express uncertainty when evidence is missing. |
| 3. Familiar people | A local webcam test distinguishes enrolled people from unknown visitors. A returning person can resume a shared activity. | Separate recordings cover recognition, missed matches, wrong names and correction. [Face recognition research](docs/face-recognition-research-2026-11-18.md) |
| 4. Fast and deep reasoning | Everyday requests use the fast model. A difficult task can invoke a stronger model. | The same task set shows when escalation helps, with measured latency, cost and a budget limit. [Model platform research](docs/model-platform-research-2026-11-17.md) |
| 5. Robot connection | The Windows core sends one command through the API and reports the result from the Linux robot. | A fake device proves the request and feedback flow first. The real head-control interface is implemented and verified before physical integration. [Command demo candidate](docs/discovery-2026-11-17.md) |

The conversation and perception stages share the same person and episode IDs.
The reasoning and robot experiments can advance independently once their
inputs are ready. The Windows core owns memory and reasoning. The Linux project
owns ROS, Gazebo, and hardware control. They cooperate through an API.

**Later ideas** include image and place recognition, group turn-taking,
long-term forgetting, richer simulated emotions, and autonomous exploration.
Add them after a milestone reveals a concrete need or when you choose a new
demonstration around one of them.

The [place recognition experiment](docs/place-recognition-2026-11-30.md) covers
recognizing a taught apartment or room after returning, including tentative
matches and unknown places.

## How to use this roadmap

- Keep one primary milestone in focus and put new ideas under a later stage.
- Give each milestone one demonstration you can observe and a check that proves
  it works. Record the outcome and the next action in project state.
- Use the journal for decisions and findings that will matter in future chats.
