# 07. Embodiment

How can the core communicate its intent to a particular body and learn what actually happened? The core and the robot are separate projects that communicate through an API. The protocol is still open.

## 07.01 Hardware Abstraction

Common interfaces for different physical bodies.

## 07.02 ROS 2 Integration

Information exchange between the core and the robot through an adapter and an API.

The Linux robot project documents ROS 2 and its simulation setup. At the last source inspection, head tilt control was specified. A working control interface still needs verification. [Robot source inspection](../../docs/discovery-2026-11-17.md)

## 07.03 Action Execution

Command execution, feedback, and confirmation of the result.

For a head movement, distinguish sending the command, receiving acceptance, and reaching the target position. A simulated device is proposed for testing the full sequence. [Command and feedback scenario](../../docs/discovery-2026-11-17.md)

## 07.04 Behavior Control

Behavior trees and control of action sequences.

## 07.05 Navigation & Motion

Navigation, motion planning, and actuator control.

## 07.06 Physical Safety

Motion limits, emergency stops, and execution monitoring.

## 07.07 Communication Output

Speech synthesis, expressive motion, and nonverbal interaction.

[Research catalog](../README.md) · [Technology registry](../TECHNOLOGY_REGISTRY.md)
