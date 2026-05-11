# VEX Robotics AI — Wiki Index

> Team 3177B | Seasons: 2025-2026 (Push Back) and later
> Maintained by Jarvis

---

## Season Overview
- [[vex-robotics/season-2025-2026-push-back|Season 2025-2026: Push Back]] — game rules, scoring, phases

## Hardware & Robot Specs
- [[vex-robotics/robot-specs|Robot Hardware Specs]] — 6WD tank, motors, sensors, physical dimensions
- [[vex-robotics/sensors|Sensor Configuration]] — odometry, inertial, (GPS备选), limit switches

## Jetson Nano ↔ V5 Communication
- [[vex-robotics/jetson-v5-communication|Jetson Nano ↔ V5 Communication]] — ai::jetson class, USB serial protocol, ROS 2 nodes

## Vision & Detection
- [[vex-robotics/object-detection|Object Detection Pipeline]] — YOLO on Jetson, USB camera, TensorRT inference
- [[vex-robotics/yolo-labels|YOLO Labels]] — Red_Ball, Blue_Ball, Mobile_Goal, Heuristic_Zone

## Navigation & Path Planning
- [[vex-robotics/pure-pursuit|Navigation: Pure Pursuit]] — lookahead circle, signed curvature, path following
- [[vex-robotics/pid-control|PID Control]] — turning PID, drive PID, tuning guide
- [[vex-robotics/odometry|Odometry]] — tracking wheel math, heading integration, GPS vs odometry
- [[vex-robotics/field-coordinates|Field Coordinates]] — path.jerryio.com format, waypoints, field layout

## Code Reference
- [[vex-robotics/code-architecture|Code Architecture]] — V5 C++ (ai::jetson, state machine) + Jetson Python (ROS 2 nodes)
- [[vex-robotics/autonomous-routines|Autonomous Routines]] — SEARCH → COLLECT → DRIVE_TO_GOAL → SCORE → PARK

## Projects
- [[vex-robotics/ai-pushback|ai-pushback.md]] — original compiled guide (game overview, code snippets, PID, pure pursuit)
- [[vex-robotics/pure-pursuit-pid|pure-pursuit-pid.md]] — beginner-friendly plain-English guide

## External Resources
- [path.jerryio.com](https://path.jerryio.com) — field waypoint planner (VEX GPS coords, cm units)
- [VEX AI Competition](https://www.roboticseducation.org/vex-ai-competition/) — official info
- [Exit6PushBackVAI (GitHub)](https://github.com/Dragonix22/Exit6PushBackVAI) — verified VEX AI Push Back reference code
- [Jec557/Adaptive-Pure-Pursuit (GitHub)](https://github.com/Jec557/Adaptive-Pure-Pursuit) — Team 955R pure pursuit

## Related
- [[robotics|Robotics]] — general robotics concepts
