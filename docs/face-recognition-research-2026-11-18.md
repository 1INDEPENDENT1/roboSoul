# Face recognition and social interaction

2026-11-18, Europe/Moscow. Research and proposed evaluation for a companion
robot recognizing a small set of people who choose to enroll.

## Library options

| Option | Role | Considerations |
| --- | --- | --- |
| DeepFace | Compare detector and recognizer combinations using `represent`, `verify`, and `find` | Good experimentation interface. Pin the exact detector, weights, and preprocessing. The wrapper's MIT license and the model weights' terms are separate. |
| OpenCV YuNet and SFace | YuNet detects faces and landmarks. SFace aligns faces and produces features for comparison. | Proposed CPU baseline. OpenCV publishes Windows x64 Python wheels and documents the ONNX pipeline. The model directories provide MIT and Apache 2.0 licenses, respectively. |
| InsightFace | Another candidate if the baseline struggles with real camera conditions | Python code is MIT. The public pretrained models supplied by InsightFace are restricted to non-commercial research. Verify the exact model's terms before choosing it. |

Start by comparing OpenCV YuNet and SFace against one explicitly configured
DeepFace pipeline on the same material. Use a local Python component on Windows.
The Linux robot can provide camera observations through the API when available.
Keep recognition behind an interface so the chosen library can change while
person IDs and social memory remain usable. For a small roster, compare against
the enrolled templates directly. Record the embedding model and preprocessing
version so templates from different configurations stay distinguishable.

## From a camera frame to a social interaction

1. With the person's agreement, associate a few clear reference views with
   their existing person ID. Retain templates locally. Make reference photo
   storage optional and support removing both photos and derived templates.
2. Detect and align faces. Use clear observations across a short track to
   compare against the enrolled set. Consider both the best match and how close
   the runner-up is. Tune the decision using separate evaluation recordings.
3. Return a named match, an ambiguous result, or unknown. Use a neutral greeting
   for unknown or uncertain results and offer a natural way to introduce oneself
   or correct attribution. Avoid retaining templates from unregistered visitors.
4. Send the conversational agent a person ID or temporary participant ID and
   a limited set of relevant memories. Face templates and frames stay in local
   perception. Use recognition as an input for social context, with separate
   authority for access to private information and consequential commands.

Track who is present, who is speaking, and who is being addressed independently.
An identified face in view still leaves the speaker uncertain. Start with one
participant in a conversation and add group turn-taking later. An interaction
may initially belong to an anonymous session participant. Once confirmed, it
can be linked to the person's profile. If corrected, revise the affected
interaction and recompute any dependent familiarity or preference. Learn about
people from their statements and shared experiences. Facial appearance does
not enter the relationship or simulated attitude update.

## Proposed evaluation

- Test on the native Windows CPU with volunteered webcam clips. Hold out entire
  visits from enrollment. Include enrolled and unregistered participants,
  similar-looking people, different lighting and angles, and two faces in view.
- Record wrong names separately from missed greetings, unknown results and time
  to a stable decision. Prefer a missed greeting to applying the wrong personal
  history. Tune on one set and evaluate on a separate set. Avoid treating a raw
  similarity score as a probability or taking a threshold from a photo benchmark.
- Verify that correcting identification restores the right memory links, that
  deleting enrollment stops future face matching, and that speaker ambiguity
  cannot attach another person's words to a known profile.

Local inspection confirmed 64-bit AMD64 Windows Python. `cv2`, `deepface`, and
`insightface` were absent from that interpreter. Published OpenCV Windows x64
wheels were verified in the package listing. Package installation, matching
quality, latency, and robot camera integration remain untested.

## References

- [DeepFace project and API examples](https://github.com/serengil/deepface)
- [DeepFace model weights and licensing](https://github.com/serengil/deepface_models/blob/main/README.md)
- [OpenCV face detection and recognition tutorial](https://docs.opencv.org/4.x/d0/dd4/tutorial_dnn_face.html)
- [YuNet license](https://raw.githubusercontent.com/opencv/opencv_zoo/main/models/face_detection_yunet/LICENSE)
- [SFace license](https://raw.githubusercontent.com/opencv/opencv_zoo/main/models/face_recognition_sface/LICENSE)
- [OpenCV Windows package files](https://pypi.org/project/opencv-python/#files)
- [InsightFace Python model licensing](https://github.com/deepinsight/insightface/blob/master/python-package/docs/model_zoo.md)
- [NIST FRTE 1:N identification and error measures](https://pages.nist.gov/frvt/html/frvt1N.html)
- [TalkNet research on active speaker detection](https://arxiv.org/abs/2107.06592)
