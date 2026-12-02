# Robo Soul memory design proposal

2026-11-18, Europe/Moscow. This records the user's goals and a design for
discussion. Runtime behavior, score weights, retention periods, image model,
and database selection remain open.

The user wants Robo Soul to remember when and where things happened, distinguish
similar objects, recognize familiar rooms, and develop simulated interests and
attitudes through experience. The same memories should serve both reasoning tiers
and survive changes of model or body.

## What to remember

| Record | Meaning | Example |
| --- | --- | --- |
| Episode | One occurrence with time, source, place, participants and what was observed | A blue mug was seen on the hall table on Tuesday |
| Entity | A particular person, animal, object, place or landmark with a stable ID | The blue mug with a chipped handle |
| Claim or relationship | A dated, attributable statement about or between entities | George says this mug belongs to him. It was last seen in the hall. |
| Evidence | An observation, selected photo crop, pose, map ID or user confirmation | A photo of the chipped handle and the episode it came from |
| Internal state | The robot's familiarity, curiosity, simulated enjoyment and preferences | Visits to the study often lead to an interesting interaction |

An episode keeps the best available occurrence time separately from the times
it was observed, stored, or recalled. Keep the source and time precision, and
allow unknown or approximate times. A delayed observation can be stored today
while still appearing under yesterday. A later recall can raise accessibility
without changing the timeline.

Use typed profiles with a small shared set of fields. Allow category levels such
as `object → household item → mug` and place levels such as `home → floor → room →
landmark`. A particular mug has its own ID. People can have a confirmed name,
aliases, stated preferences and interaction history. Animals can have a name,
species and observed routines. Objects can have distinctive marks, last known
location and visual references. Places can link to visits, landmarks, neighboring
places and an optional map reference from the robot API.

Record source and status on each claim. “George said he likes tea,” “George
drank tea here twice,” and “Robo Soul suspects he prefers tea” have different
evidence. Corrections update which claims are active and trigger recalculation of
dependent summaries or relationship state. Keep conflicting observations visible
until resolved. An uncertain interpretation of a person's mood or character
should stay provisional and be easy to correct.

## Recognition and recall

```mermaid
flowchart LR
    O[Observation from robot API or user] --> E[Dated episode and evidence]
    E --> M[Compare with known entities]
    M --> P[Profiles, places and candidate matches]
    E --> S[Update simulated interests]
    P --> R[Retrieve relevant memories]
    E --> R
    S --> R
    R --> A[Everyday agent or deep reasoner]
```

For objects, search for plausible visual neighbors, then compare distinctive
features, recent locations, and continuity across observations. Outcomes should
include *known instance*, *similar or possible match*, and *new or unknown*.
Two identical mugs can remain unresolved until better evidence arrives. Keep
candidate links reversible so a mistaken merge can be corrected.

For rooms, combine several views with landmarks, recent room transitions and
map/pose information when available. Record visits and useful observations such
as the location of the charging dock separately from a camera match. Support
changed lighting and viewpoint, and test lookalike rooms. Visual place recognition
research documents cases where different places under similar lighting resemble
each other more than two views of the same place.

See the [place recognition experiment](place-recognition-2026-11-30.md) for
taught apartment and room IDs, visual evidence, and tentative matches.

For people, begin with self-introduction or user confirmation for linking to a
named profile. A camera observation can stay anonymous. Keep what Robo Soul
experienced with a person separate from what it was told and from its own
simulated attitude. Avoid inferring personality or relationship state from a
person's appearance. Use selected, permitted images for visual memory. Define
retention and access before adding real personal images. Include associated crops,
embeddings, and search indexes in deletion behavior.

See the [face recognition research](face-recognition-research-2026-11-18.md)
for local matching of enrolled people, handling uncertainty, and using an
identity match to retrieve the appropriate social memories.

For search, filter first by access, date range, place, and entity type when the
question supplies those constraints. Rank candidates by relevance, recency, and
importance, with a limited boost for familiarity or current interest where the
task calls for it. A direct question about a specific person, object or date
should still work when Robo Soul has little interest in it. Return short results
with the supporting episode IDs and uncertainty so either model can explain what
it knows. Use queries over dates and known IDs as the baseline. Collect examples
of missed episodes to evaluate whether text or image search would improve recall.

## Importance, forgetting and interests

Keep three mechanisms independent:

1. **Accessibility** can decay with age. Older routine episodes rank lower when
   equally relevant, and a relevant cue can bring an old episode back. Keep a
   separate last recalled timestamp to study reinforcement without confusing it
   with age. Use a configurable curve and a controlled clock for tests.
2. **Importance** records why an episode should stay useful. Candidate signals
   include explicit user pins, lasting changes, unresolved tasks, meaningful
   interactions and repeated patterns. Keep the reasons so ranking is explainable.
   Consolidate repetitive detections into a visit or pattern with dates/counts.
   Retention controls separately decide when raw details and photos expire.
3. **Interest and attitude** are simulated internal state. Familiarity can rise
   with distinct encounters. Curiosity can rise with novelty or an open question
   and subside after repeated exposure. Enjoyment can update after a rewarding
   interaction. Store the cause of each update, damp repeated frames, and let
   temporary reactions return toward baseline over time. A slower preference
   can survive across visits and shape what Robo Soul asks about or explores.

For example, Robo Soul may become curious about a new object in the study.
After seeing it unchanged for several visits, its curiosity can fade while it
still recognizes the object. If a person often plays with it there, that history
can make the room a preferred exploration destination. Permissions and user
instructions continue to govern where it can explore. Interest cannot confirm an
identity or establish a fact about a person.

## Unpredictable interests that develop over time

The user wants to be able to guess what Robo Soul might like and still be
surprised. It should be possible to look back and understand how an interest
formed. I propose two sources of variation:

- **First impressions.** On the first meaningful encounter with an object,
  give it a small random adjustment to its initial interest score. Save that
  adjustment with the object's identity so repeat sightings and restarts keep
  the same starting point. Novelty, the robot's existing preferences, and later
  interactions can strengthen or weaken the interest. Two similar objects can
  start out differently, and experience can eventually reverse that ordering.
- **Occasional exploration.** When several optional things are worth exploring,
  give the more interesting options better odds while leaving some chance of
  choosing another. Sample only among eligible options after applying user
  instructions and permissions. Interest can guide what to explore. Factual
  recall, entity matching and command validation continue to use their own rules.

Record the initial adjustment and the experiences that changed the score. If
Robo Soul first chose the plain wooden cube out of curiosity, then repeatedly
returned because of a game it played with the cube, both parts belong in the
explanation. The initial variation should remain small enough for experience
to shape the preference. Its range and the frequency of occasional exploration
are tuning choices.

## Storage and the first demonstration

SQLite is one candidate for storing events, entity IDs, claims, relationships
and state changes in the Windows AI Core. The first demo can look up yesterday's
game by date and follow its links to the mug, source and interest change.
That gives us a baseline without a full-text index. If a later question identifies
an episode only by words in its notes, compare a plain text scan and FTS5 on the
same questions and episodes. Check which expected episodes each returns, which
unrelated ones it includes, and whether lookup time matters at the intended scale.

The broader design proposes storing selected images as files owned by the AI Core,
with database references and a media retention policy. An optional similarity
index can be added when a labeled image corpus exists. Record the embedding
model/version so the index can be rebuilt. The Linux robot can send observations
through its API. Both reasoning tiers read the same core memory service.

First, replay an offline fixture with several dates, two near-identical mugs,
two rooms, one named person and one animal. Use explicit user confirmations for
identity and scripted evidence for ambiguous matches. Save it, restart the
application, and check that:

- A late report appears on the day the event happened. A historical query finds
  an old episode even when newer routine records rank higher in general recall.
- Two similar objects remain distinct when identity is ambiguous. User
  confirmation resolves the match and a later correction can reverse it.
- Repeated observations of one visit do not inflate encounter counts. A new
  interaction changes simulated interest, which survives restart and can fade as
  the test clock advances.
- Replay the same encounters using fixed random seeds that yield different
  first impressions. The same seed and event sequence reproduce the scores and
  choices. Replaying an encounter or restarting preserves the saved adjustment.
  Later positive experiences can outweigh it, and sampling always picks from
  eligible options.
- A pinned episode stays retrievable while routine detail is consolidated.
  Expired or deleted media is absent from retrieval, including derived indexes
  when those are present.
- Each answer can identify the underlying episode or distinguish when it is
  missing evidence. The fixture can run without hardware or paid model calls.

Which milestone comes first remains open. This fixture could be the first
product demonstration or follow the previously proposed offline tool loop. Real
visual recognition should have its own evaluation with repeated views of the
same instance and hard negatives, including visually similar objects and rooms.

Local feasibility check passed on Python 3.11.8 and SQLite 3.43.1. An in-memory
FTS5 table returned the expected row for `mug`. That verifies local text-index
availability. Persistence, rankings, identity, photos and robot connectivity
still require implementation and behavioral tests.

## References

- [Park et al., Generative Agents](https://arxiv.org/abs/2304.03442) combines
  recency, relevance and importance for retrieval in a simulated environment.
- [Schubert et al., visual place recognition under changing conditions](https://arxiv.org/abs/2001.08960)
  shows why appearance alone can yield incorrect place matches.
- [SQLite FTS5 documentation](https://sqlite.org/fts5.html) describes full-text
  search over text records.
