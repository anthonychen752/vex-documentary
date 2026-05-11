# Sensor Configuration — 3177B

> Odometry-only (NO GPS). Localization via tracking wheel + inertial.

---

## Active Sensors

| Sensor | Port | Type | Purpose |
|--------|------|------|---------|
| Inertial (IMU) | PORT 7 | VEX Inertial | Heading (θ), rotation rate |
| Tracking wheel | PORT 20 | VEX Rotation | Dead-reckoning: x, y position |

> **No GPS sensor.** The field does have VEX GPS strips, but 3177B uses odometry-only for localization.

---

## Inertial Sensor (PORT 7)

```cpp
vex::inertial Inertial(PORT7);
```

### What it measures
| Value | Range | Unit |
|-------|-------|------|
| Heading | 0° – 360° | degrees |
| Rotation rate | −2000 to +2000 | deg/s |

### Usage
```cpp
float heading = Inertial.heading();       // 0-360°
float rate = Inertial.rotation(rpm);     // deg/s
Inertial.calibrate();                    // call at match start
while (Inertial.isCalibrating()) wait;
```

---

## Tracking Wheel (PORT 20)

```cpp
vex::rotation Tracker(PORT20);
```

### Physical specs
| | |
|---|---|
| Wheel diameter | 2.0 inches |
| Circumference | 6.28 inches |
| Distance per degree | 0.01745 in/deg |

### Usage
```cpp
float trackerDeg = Tracker.position(deg);
float distInches = trackerDeg * 0.01745f;
```

---

## Odometry Math

The robot tracks its position (x, y) relative to field origin using the tracking wheel:

```cpp
// Each update (~50-100 Hz):
float d = trackerDeg * 0.01745f;  // inches traveled since last check
float heading = Inertial.heading(); // degrees

x += d * cosd(heading);
y += d * sind(heading);
```

### Why tracking wheel and not drive encoders?
- Tracking wheel is omni — no wheel slip from sideways forces
- Drive wheels may slip during turns
- Tracking wheel gives pure forward/back motion

---

## Heading from Inertial

The inertial sensor gives heading directly, but it can drift over long periods. Best practice:

1. Use inertial for **rate** (how fast turning) during maneuvers
2. Use inertial for **heading** when precision is needed
3. Reset or recalibrate at match start

---

## GPS备选 (NOT USED)

If GPS were added later:

```cpp
vex::gps GPS(PORT9, 0, -165, distanceUnits::mm, 180);
```

| | |
|---|---|
| Field strips required | Yes |
| Position accuracy | ±1–3 cm |
| Update rate | ~10–15 Hz |
| Coordinate system | Meters from field center |

> **Recommendation:** Use GPS to correct odometry drift every 0.5s rather than replacing it.

---

## Sensor Fusion (Best Practice)

```
┌─────────────────────────────┐
│  Every ~100ms:              │
│    GPS_reading = GPS.x,y    │
│    if GPS.available:        │
│      x = GPS_reading        │
│      y = GPS_reading        │
│      θ = GPS.heading()      │
│      Reset odometry         │
│                             │
│  Between GPS updates:       │
│    Use odometry             │
│    (more precise, 50-100Hz) │
└─────────────────────────────┘
```

This gives you:
- GPS: absolute position accuracy (no drift)
- Odometry: smooth, high-frequency updates

> Currently 3177B uses **odometry only** — GPS to be added as future improvement.
