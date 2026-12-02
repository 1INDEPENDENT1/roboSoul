# 02. Perception

What can the core learn about its surroundings from an observation? Robo Soul needs to distinguish similar objects, recognize familiar people and previously visited rooms, and express uncertainty when a match is weak.

## 02.01 Human Perception

Face Detection, Face Recognition, Person Re-Identification, Person Tracking, Human Pose Estimation, Human Activity Recognition.

The proposed comparison uses OpenCV YuNet/SFace and DeepFace to recognize people who agree to provide reference samples. Evaluation on camera recordings is pending. [Face recognition study](../../docs/face-recognition-research-2026-11-18.md)

## 02.02 Social Perception

Gaze Estimation, Eye Contact Detection, Head Pose Estimation, Facial Expression Recognition, Gesture Recognition, Active Speaker Detection, Addressee Detection, Social Engagement Detection.

When a familiar person appears in the frame, two questions remain. Who spoke, and whom were they addressing? A mistake could attach the speaker's words to someone else's history. [Social interaction scenario](../../docs/face-recognition-research-2026-11-18.md)

## 02.03 Object Perception

Object Detection, Object Recognition, Object Re-Identification, Object Tracking, Instance Segmentation, Open Vocabulary Detection.

In the two-mug scenario, recognizing the category “mug” still leaves two possible objects. The first demo uses scripted observations. A separate experiment would evaluate identification from images. [Memory demo](../../ROADMAP.md)

## 02.04 Spatial Perception

Indoor Scene Recognition, Visual Place Recognition, Depth Estimation, Semantic SLAM, Scene Change Detection, Spatial Relationships, 3D Scene Graphs.

The proposed experiment uses repeat visits. Robo Soul might recognize the apartment even when two of its rooms are hard to tell apart. [Apartment and room recognition](../../docs/place-recognition-2026-11-30.md)

## 02.05 Audio Perception

Speech Recognition, Speaker Recognition, Speaker Diarization, Sound Source Localization, Environmental Sound Recognition, Prosody Analysis.

## 02.06 Multimodal Perception

Sensor Fusion, Vision Language Models, Scene Understanding, Audio-Visual Understanding, Video Understanding.

[Research catalog](../README.md) · [Technology registry](../TECHNOLOGY_REGISTRY.md)
