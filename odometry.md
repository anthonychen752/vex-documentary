# Odometry — Dead-Reckoning

> How the robot knows where it is using tracking wheel + inertial.

---

## The Idea

The robot doesn't know its GPS coordinates — it **counts how far it's traveled** and computes position from that. This is called **dead-reckoning** (ded reckoning = deduced reckoning).

---

## Odometry vs GPS

| | Odometry | GPS |
|---|---|---|
| Update rate | 50–100 Hz | ~10–15 Hz |
| Accuracy (short range) | Very high | ±1–3 cm |
| Accuracy (long range) | Drifts over time | Stable |
| Field prep needed | No | Yes (strips) |
| Absolute position | No (relative) | Yes |

**Best approach:** Use both — GPS for absolute position, odometry for high-frequency updates.

> 3177B currently uses **odometry only** (no GPS).

---

## The Tracking Wheel

A small 2.0-inch omni wheel mounted perpendicular to the drive direction.

```
┌─────────┐
│  Drive  │ ← rolls forward/backward
│  wheels │
│         │
│  [TRK]  │ ← tracking wheel: rolls sideways (omni), no slip
└─────────┘
```

Why omni? So it doesn't resist sideways motion during turns — only rolls forward/back.

---

## The Math

Each loop (~50-100 times per second):

```cpp
// 1. How far did the tracking wheel move?
float trackerDeg = Tracker.position(deg);  // cumulative degrees
float d_inches = trackerDeg * DIST_PER_DEG;  // 0.01745 in/deg

// 2. What's the robot's current heading?
float heading = Inertial.heading();  // 0-360 degrees

// 3. Update x, y
x += d_inches * cosf(heading * DEG2RAD);
y += d_inches * sinf(heading * DEG2RAD);

// 4. Reset tracker for next delta
Tracker.resetPosition();
```

---

## Constants

```cpp
const float TRACKER_DIAMETER = 2.0f;  // inches
const float TRACKER_CIRC = PI * TRACKER_DIAMETER;  // 6.28 inches
const float DIST_PER_DEG = TRACKER_CIRC / 360.0f;  // 0.01745 in/deg
const float DEG2RAD = PI / 180.0f;
```

---

## Tracking Wheel vs Drive Encoders

| | Tracking Wheel | Drive Encoders |
|---|---|---|
| Slip during turns | No (omni) | Yes (lateral slip) |
| Pure forward motion | Yes | Yes |
| Mount | Perpendicular to drive | Part of drive |
| Reliability | Higher | Lower (slip) |

**Always use tracking wheel for odometry**, not drive encoders. Drive wheels slip during turns; the tracking wheel's omni rollers don't resist sideways motion, so it only measures true forward/back movement.

---

## Odometry Struct

```cpp
struct Odometry {
    float x, y;      // position in inches
    float theta;      // heading in degrees
    float prevTracker; // previous tracker position for delta

    void update(float trackerDeg) {
        float d = (trackerDeg - prevTracker) * DIST_PER_DEG;
        prevTracker = trackerDeg;

        x += d * cosf(theta * DEG2RAD);
        y += d * sinf(theta * DEG2RAD);
    }

    void setHeading(float h) { theta = h; }
};
```

---

## Heading from Inertial

The inertial sensor gives heading directly:

```cpp
float theta = Inertial.heading();  // 0 to 360 degrees
```

**Note:** Heading increases clockwise (0° = North, 90° = East). Check your coordinate system matches path.jerryio.com (X-East, Y-North, 0° = North).

---

## Drift and Correction

Odometry drifts because small errors accumulate:
- Wheel slip
- Tracker slip
- Resolution rounding

**GPS correction** (if GPS added):
```cpp
if (gpsUpdateTimer.elapsed() > 500) {  // every 500ms
    x = GPS.xPosition() * 100.0f;  // meters → cm
    y = GPS.yPosition() * 100.0f;
    theta = GPS.heading();
    gpsUpdateTimer.reset();
}
```

---

## Field Coordinate System

| | |
|---|---|
| Unit | Centimeters (cm) |
| Origin | Field center (0, 0) |
| X+ | East |
| Y+ | North |
| θ = 0° | Facing north (+Y) |

If using inches internally, convert at boundaries:
```cpp
float x_cm = x_inches * 2.54f;
float y_cm = y_inches * 2.54f;
```
