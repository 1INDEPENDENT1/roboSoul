# Recognizing apartments and rooms

2026-11-30, Europe/Moscow. Proposed perception experiment after the offline
memory demo. Goal: recognize a previously taught apartment or room after
Robo Soul is carried away and brought back, and express uncertainty when needed.

## What the Quest example suggests

Meta describes Oculus Insight as a camera and inertial tracking system that
builds a map and estimates headset pose in it. Meta's Quest help also describes
stored boundary anchors and spatial services that help remember boundaries
across sessions. These sources explain the general separation between tracking
in a space and recalling a boundary tied to that space. They do not specify
the exact Quest 2 algorithm for selecting a previously saved boundary.

Useful distinction for Robo Soul: place recognition asks “Which apartment or
room does this look like?” Relocalization asks “Where am I within the saved
map?” The first can support conversation and episodic memory. The second is
needed if a robot wants to navigate to a coordinate on that map.

## Proposed first experiment

1. **Teach places.** Give each apartment and room a stable ID. Label a few
   reference views per room from the intended camera height, angles and lighting.
   Favor fixed visual clues such as door frames, wall patterns or a distinctive
   window. Record nearby rooms when known.
2. **Look again after a fresh start.** Collect a short set of distinct views.
   Compare against references across all enrolled apartments. OpenCV ORB is a
   candidate baseline for matching local features from overlapping views.
   If viewpoint or light changes break recall, evaluate a dedicated place
   descriptor for candidate retrieval and verify candidates with local features.
3. **Compare distinct places.** Use the strength and spread of matched features,
   image quality, agreement across distinct views, and the gap to the next
   best room. Several nearly identical frames count as one piece of evidence.
   Adjacent-room history can help during continuous motion. Clear stale context
   on restart or after carrying the robot into an unfamiliar area.
4. **Report what is supported.** Return apartment and room separately with
   `unknown`, `tentative`, or `recognized` status and evidence references. The
   robot may recognize the apartment and still be unsure which room it is in.
   Check with the user or collect another view when candidates are close.

A printed AprilTag is an optional reference for teaching or checking the
answer during testing. For a marker-free evaluation, hide it from the tested
images so the result depends on the room itself.

The Windows core keeps place IDs, evidence and related memories. The body
supplies observations through the API. If navigation later supplies a map ID
and pose, associate them with the place while preserving their source. A room
recognition result alone cannot authorize driving or assert navigation pose.

## What a score means

Initially use a **match score** and status. A score of 0.78 can express a
tentative guess in the demo. Interpreting it as a 78% probability requires
calibration on representative, labeled revisits with unknown places included.
Comparing scores alone cannot distinguish a close runner-up from a clear match.

| Example | What Robo Soul might say |
| --- | --- |
| Several distinct views agree on the apartment but two rooms look similar | “I think I’m back in your apartment. This might be the study, but I’m not sure.” |
| Another view confirms the distinctive study window and door | “This looks like the study. I recognize the window and doorway.” |
| All matches are weak | “I don’t recognize this room yet.” |

## First measurable result

Collect short clips or photos from at least two known rooms and one unregistered
room. Build references from one visit and evaluate on another. Include a lighting
change, a changed viewpoint, lookalike rooms, and a reset between visits so the
answer cannot be carried over from the previous location. Add a second apartment
before evaluating cross-apartment recognition. Report correct, tentative,
unknown and wrong accepted matches separately for apartment and room. Prefer
an honest unknown result to a wrong confident match. Tune thresholds on separate
examples from the final test.

This is a proposed design. Camera matching, thresholds, and performance have
yet to be tested in Robo Soul.

## References

- [Meta engineering overview of Oculus Insight](https://ai.meta.com/blog/powered-by-ai-oculus-insight)
- [Meta Quest boundary setup and stored anchors](https://www.meta.com/help/quest/463504908043519/)
- [Meta Quest spatial data and boundary recall](https://www.meta.com/help/quest/625635239532590/)
- [OpenCV ORB feature matching tutorial](https://docs.opencv.org/4.5.5/dc/dc3/tutorial_py_matcher.html)
- [NetVLAD visual place recognition research](https://openaccess.thecvf.com/content_cvpr_2016/html/Arandjelovic_NetVLAD_CNN_Architecture_CVPR_2016_paper.html)
- [APRIL Robotics Laboratory AprilTag](https://april.eecs.umich.edu/software/apriltag)
