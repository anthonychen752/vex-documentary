# Robot Hardware Specs — 3177B (VEX AI 2025-2026)

> Tank 6WD | Push Back Season

---

## Drive System

| Component | Value |
|-----------|-------|
| Drive type | Tank 6WD (6-wheeled) |
| Motors per side | 3 × V5 motors @ 450 RPM |
| Drive wheel diameter | 3.25 inches |
| Motor gearing | 6:1 (450 RPM output) |
| Track width | 304.8 mm (12.0 inches) |
| Drive configuration | Tank (left/right sides) |

## Chassis

| Component | Value |
|-----------|-------|
| Wheel type | Unknown (3.25" omnis or traction) |
| Tracking wheel | 2.0-inch omni (vertical) |
| Base width | ~12–14 inches |
| Length | ~16–20 inches |

## Sensors

| Sensor | Port | Purpose |
|--------|------|---------|
| Inertial (IMU) | PORT 7 | Heading / rotation rate |
| Tracking wheel | PORT 20 | Dead-reckoning (vertical 2" omni) |
| USB Camera | Jetson Nano USB | Object detection |
| VEX GPS | — | **NOT USED** — odometry only |

> **Note:** No GPS sensor. Localization is odometry-only using tracking wheel + inertial sensor.

## Jetson Nano

| Component | Value |
|-----------|-------|
| Model | Jetson Nano (4GB) |
| OS | JetPack 6.2 (Ubuntu 22.04) |
| ROS 2 | Humble |
| Vision | USB camera + YOLO (custom-trained) |
| Communication | USB serial → V5 (`/dev/serial1`) |
| IP | 192.168.68.75 |

## V5 Brain

| Component | Value |
|-----------|-------|
| Communication | `ai::jetson` class (VEX built-in) |
| Serial | USB serial `/dev/serial1` |
| Protocol | Handled by `ai::jetson` (not custom parser) |

## Motor Ports (TBD — to be filled in)

| Motor | Port |
|-------|------|
| Left drive 1 | TBD |
| Left drive 2 | TBD |
| Left drive 3 | TBD |
| Right drive 1 | TBD |
| Right drive 2 | TBD |
| Right drive 3 | TBD |
| Intake/belt | TBD |
| Tracking wheel | PORT 20 |
| Inertial | PORT 7 |

---

## Motor Ratios Reference

```
Input RPM (motor) → Output RPM (wheel):
450 RPM (motor) × (motor_gear / driven_gear) = wheel_RPM

Example: 6:1 gearing → 450 / 6 = 75 RPM at wheel
```

## Wheel Circumference

```
Drive wheel (3.25" diameter):
  circumference = π × 3.25" = 10.21"

Tracking wheel (2.0" diameter):
  circumference = π × 2.0" = 6.28"
  distance per degree = 6.28" / 360 = 0.01745 in/deg
```
