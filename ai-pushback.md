# VEX AI Push Back - Programming Guide

> **Season:** 2025-2026 | **Category:** VEX Robotics AI Competition

## Overview

Push Back is a VEX AI competition where two robots (manager and worker) collaborate autonomously to collect balls and score in goals. The game involves:

1. **Isolation Phase** - Each robot works independently to collect balls
2. **Interaction Phase** - Robots work together to score points

## Key Resources

### GitHub Repository (Verified VEX AI)
- [Exit6PushBackVAI](https://github.com/Dragonix22/Exit6PushBackVAI) - 2025-2026 Push Back code (C++)

> **Note:** The `vex-ai-coach` repo (despite its name) is actually for **VEX V5RC** (standard VEX V5 Robotics Competition), not VEX AI. It does not use Jetson Nano, GPS, or AI detection — it's a Gemini-powered Q&A bot for V5RC game rules.

### Google Drive Sources (Verified VEX AI ✅)

Your own Drive contains comprehensive VEX AI Push Back resources:

| File | Type | Description |
|------|------|-------------|
| [Vex AI notes](https://docs.google.com/document/d/13-XH1jZi5FfvV2gUJEFqZpKjBwJg6NKOzsj-I1qcNLk/edit) | Doc | Git/GitHub, YOLO AI, V5+Jetson Nano, serial ports, GPS coordinates, PID control, module outlines |
| [Handling Commands Documentation](https://docs.google.com/document/d/1Wfah6K821-GEqzTW0XZSqx5Ad0v7kw3teNnVXbsU56A/edit) | Doc | **Full VEX AI Push Back code walkthrough** — SEARCH→COLLECT→SCORE state machine, GPS navigation, config values. ⚠️ Verify AI Vision usage — your setup uses USB camera on Jetson Nano instead. |
| [Untitled document](https://docs.google.com/document/d/12BGPg69qmeNEZx3x-bheFl8oLh_li0_yO70jZPeTyH8/edit) | Doc | **AI Object Detection beginner's guide** — CNNs, YOLO26, training, Jetson Nano inference pipeline, VEX AI system architecture |
| [3177B Push Back Notebook](https://docs.google.com/presentation/d/196MGAZhLwvuzzqx9PRqEFV1k9NFKJPX6SG1lBV0hnX0/edit) | Slides | ⚠️ **V5RC (standard VEX V5), not VEX AI** — No Jetson Nano. Contains useful auton path planning (Jerry.io paths), position tracking research (GPS vs odometry vs inertial), and mechanism design (3-stage intake, hoard, tongue). |

> ⚠️ **Note:** The 3177B notebook describes a **standard V5RC robot** (VEX V5 without AI hardware). Key differences from your setup: no Jetson Nano, no AI Vision, uses only V5 sensors. Useful for auton strategy and mechanism ideas, but the code and sensor pipeline will differ significantly.

### YouTube References (Mixed — Verify Before Using)
> ⚠️ **Warning:** "Push Back" exists in both VEX AI and VEX V5RC (standard VEX V5). Many YouTube results mention "V5RC" indicating non-AI content. Videos showing intake prototypes and match play may still be useful for mechanical inspiration, but the autonomous code approach differs significantly.

- "Vex Push Back Early Season Incredible Intake Prototype" (134K views)
- "9039H VEX Push Back Early Season Auto" (123K views)
- "Intense Pushback Playoffs at Highlander Summit Signature" (93K views)

---

## Code Architecture

### File Structure
```
Ai Demo/
├── main.cpp           # Main program, competition callbacks
├── ai_functions.cpp   # Movement and navigation functions
├── ai_jetson.cpp      # Jetson Nano communication
├── ai_robot_link.cpp  # VEXlink peer-to-peer communication
└── dashboard.cpp      # Brain screen status display
```

### Core Components

#### 1. GPS-Based Navigation
```cpp
gps GPS = gps(PORT9, 0, -165, distanceUnits::mm, 180);
smartdrive Drivetrain = smartdrive(leftDrive, rightDrive, GPS, 319.19, 320, 40, mm, 1);
```
- Uses GPS sensor for precise positioning
- Field is approximately 122cm x 122cm (converted to cm)

#### 2. Object Detection
```cpp
enum class OBJECT { BallRed, BallBlue, BallGreen, BallOrange, GoalRed, GoalYellow, GoalPurple };
```
- Detected via Jetson Nano camera
- `DETECTION_OBJECT` contains: `mapLocation`, `classID`, `probability`

#### 3. Two-Robot Communication (VEXlink)
```cpp
// Manager robot (PORT15)
ai::robot_link link(PORT15, "robot_32456_1", linkType::manager);

// Worker robot (PORT10)
ai::robot_link link(PORT10, "robot_32456_1", linkType::worker);
```
- Robots share location data via VEXlink
- `link.set_remote_location()` and `link.get_remote_location()`

---

## Key Functions

### Navigation

#### `distanceTo(target_x, target_y)`
Calculates Euclidean distance from current GPS position to target coordinates.

#### `calculateBearing(currX, currY, targetX, targetY)`
Calculates bearing angle (0-360°) from current position to target.

#### `turnTo(angle, tolerance, speed)`
Turns robot to face specified heading with tolerance check.

#### `moveToPosition(target_x, target_y, target_theta)`
Two-phase approach:
1. Turn and move 30% of distance at 30% speed
2. Recalculate and complete remaining 70% at 20% speed
3. Final heading adjustment

#### `driveFor(heading, distance, speed)`
Smart drive that handles forward/reverse based on heading relative to current facing.

### Object Handling

#### `goToObject(OBJECT type)`
1. Find closest detected object of specified type
2. If not found, sweep by turning and retrying
3. Move to object's map location

#### `goToGoal()`
Navigates to the closest scoring goal:
- Checks distance to all four corners (x: ±122, y: ±122)
- Selects closest goal
- Final heading faces the goal center

#### `runIntake(dir, rotations, driveForward)`
- Spins intake and belt motors
- Optional: drives forward while intaking

---

## Autonomous Routine (Isolation Phase)

```cpp
void auto_Isolation(void) {
  // 1. Calibrate GPS
  GPS.calibrate();
  waitUntil(!(GPS.isCalibrating()));

  // 2. Go to nearest blue ball
  goToObject(OBJECT::BallBlue);
  
  // 3. Intake balls while driving forward
  runIntake(directionType::fwd, 3, true);
  
  // 4. Navigate to closest goal
  goToGoal();
  
  // 5. Back up and score
  Drivetrain.driveFor(-115, distanceUnits::cm);
  Belt.setVelocity(70, pct);
  runIntake(directionType::fwd, 5, false);
  
  // 6. Back off from goal
  Drivetrain.driveFor(30, distanceUnits::cm);
}
```

---

## Push Back Strategy Tips

### Intake Design
- Use an "incredible intake prototype" - high-capacity intake for fast ball collection
- Double reverse 4-bar lift mechanism for elevation
- Meta shotgun mech design inspired by Tidal Wave 209B

### Autonomous Priorities
1. **Calibrate GPS first** - all navigation depends on accurate positioning
2. **Prioritize ball collection** - more balls = more points
3. **Efficient path planning** - minimize deadheading
4. **Partner coordination** - use VEXlink to avoid collisions

### Common Patterns
- Intake while driving toward next ball
- Score and immediately pivot to next ball
- Use goal proximity to determine which goal to target

---

## Hardware Configuration

> **Your actual setup (confirmed):**
> - **USB camera** plugged into Jetson Nano directly (NOT AI Vision Sensor)
> - **Vertical odometry wheel** for dead-reckoning
> - **GPS Sensor** for absolute field positioning
> - No AI Vision Sensor in V5 brain port

| Component | Type | Connection | Notes |
|-----------|------|------------|-------|
| USB Camera | Logitech/equivalent | Jetson Nano USB | Runs YOLO inference on Nano, sends detections to V5 |
| Odometry Wheel | Vertical | V5 rotation sensor | Dead-reckoning between GPS updates |
| GPS Sensor | VEX GPS | V5 PORT9 | Absolute X, Y, θ — calibrate at match start |
| VEXlink | VEXlink module | V5 PORT15/10 | Manager ↔ Worker coordination |

### Localization Strategy
Since you don't have an AI Vision Sensor, your localization pipeline is:
1. **GPS** gives absolute (X, Y, θ) continuously
2. **Odometry wheel** (vertical rotation sensor) tracks relative movement between GPS updates
3. **Jetson Nano** runs YOLO on USB camera → detects balls → sends target positions to V5 via serial

This is actually **more flexible** than AI Vision Sensor — you can use any USB camera and custom-trained models.

---

## Pure Pursuit Path Following

### What is Pure Pursuit?
Pure Pursuit is a path-following algorithm that makes a robot smoothly follow a list of waypoints (x, y coordinates). Unlike "turn-toward-target, drive-forward" (the approach in Exit6PushBackVAI's `moveToPosition()`), pure pursuit:

1. Looks ahead along the path at a **lookahead distance**
2. Computes the **curvature** needed to reach that lookahead point
3. Drives while continuously curving toward the path — no sharp turns, no stopping to recalculate

This results in smooth, natural-looking paths even through curves and around obstacles.

### The Algorithm (core idea)

```
1. Get current robot position (x, y, θ) from odometry or GPS
2. Find the closest path point to the robot
3. Find the LOOKAHEAD POINT — the first path point that is ≥ lookahead_distance ahead of the closest point
4. Compute curvature = 2×dx / L²  (where L = distance to lookahead point)
5. Compute left/right wheel velocities:
   v_left  = v_avg × (2 + curvature × wheel_track_width) / 2
   v_right = v_avg × (2 - curvature × wheel_track_width) / 2
6. Repeat at ~10–50 Hz
```

**Key parameters:**
| Parameter | Typical Value | Effect |
|-----------|-------------|--------|
| Lookahead distance | 6–24 inches | Larger = smoother but wider turns |
| Robot speed | 10–60 in/s | Trade-off: speed vs accuracy |
| Wheel track width | ~16 inches (measure your robot) | Affects turning sharpness |

### GPS vs Odometry — You Can Pick ONE

You mentioned you can't use both GPS and odometry simultaneously. Here's the trade-off:

**GPS-only (simpler):**
- Uses `GPS.xPosition()` / `GPS.yPosition()` / `GPS.heading()` directly
- Absolute coordinates — no drift over time
- Updates at ~10–15 Hz — enough for pure pursuit
- Less accurate than odometry for short-distance tracking (1–3 cm error)
- Field strips must be present (not on all competition fields)
- **Your current code already uses this approach**

**Odometry-only (more accurate at short range):**
- Use wheel encoder + rotation sensor to compute (x, y, θ) via dead-reckoning
- Updates at 50–100 Hz — smoother control
- Drifts over time (accumulates error)
- No field preparation needed
- More accurate than GPS for autonomous runs

**GPS + Odometry (best of both):**
- Odometry for high-frequency position updates
- GPS to periodically correct odometry drift (e.g., every 0.5 seconds)
- Most accurate overall, but more complex code

> **For your setup:** Since you have a vertical odometry wheel AND GPS, the GPS+odometry hybrid approach would give the best results. Use GPS for absolute position and odometry for high-frequency velocity/turning rate feedback. However, if you want simpler code to start, **GPS-only is sufficient** and the Exit6PushBackVAI `moveToPosition()` approach is a good starting point.

### Your Current `moveToPosition()` vs True Pure Pursuit

The code in Exit6PushBackVAI's `ai_functions.cpp` uses this approach:
```
moveToPosition(target_x, target_y):
  1. Calculate bearing to target
  2. Turn to face it
  3. Drive 30% of distance at 30% speed
  4. Recalculate bearing
  5. Turn to face it again
  6. Drive remaining 70% at 20% speed
  7. Turn to final heading
```

This is **NOT true pure pursuit** — it's sequential waypoint-to-waypoint with stops in between. To upgrade:

**Option A: Upgrade to Pure Pursuit on V5 Brain (moderate difficulty)**
- Pre-calculate your path as an array of `{x, y}` waypoints
- Implement pure pursuit using the lookahead circle algorithm
- Run directly on VEX V5 brain with VEXcode Pro
- Use GPS for position feedback

**Option B: Run Pure Pursuit on Jetson Nano (recommended for you)**
- Since your Jetson Nano already runs YOLO, it can also run pure pursuit calculations
- Offload path planning from V5 brain to Nano
- Send velocity commands (left/right wheel % or RPM) to V5 via serial
- This is what Team 955R does — they use an external computer precisely because V5 can't handle the math fast enough

### GitHub References (VEX Pure Pursuit Implementations)

| Repo | Description | Sensor Used |
|------|-------------|-------------|
| [Jec557/Adaptive-Pure-Pursuit](https://github.com/Jec557/Adaptive-Pure-Pursuit) | Team 955R's adaptive pure pursuit with curvature-based velocity profiling, path smoothing | Odometry (FRC-style) |
| [shawn-rhoads/Pure_Pursuit](https://github.com/shawn-rhoads/Pure_Pursuit) | VEX Tipping Point pure pursuit library | VEX Odometry |
| [Github11200/Pure-Pursuit-Simulator](https://github.com/Github11200/Pure-Pursuit-Simulator) | VEX pure pursuit simulator + waypoint generator | Any |

> **Team 955R note:** Their code runs on an external computer (cpp.sh) because "the VEX brain cannot handle it." Your Jetson Nano is essentially that external computer — use it.

### Recommended Starting Point for Your Setup

1. **Start with your GPS-only** — `moveToPosition()` already works, build confidence
2. **Add waypoints** — replace the single-target approach with a list of waypoints: `goToWaypoints({ {0,0}, {50,30}, {100,0}, ... })`
3. **Implement lookahead** — for each waypoint list, find the lookahead point and compute curvature
4. **Move to Jetson Nano** if V5 brain can't keep up

---

## PID Control

### What is PID?
PID (Proportional-Integral-Derivative) is a control loop that makes a robot reach and hold a target value — like a desired heading, distance, or speed. It's the foundation of both turning-in-place and drive-to-point.

**The formula:**
```
output = Kp × error + Ki × ∫error + Kd × d(error)/dt
```

Where:
- **P (Proportional)** = `Kp × error` — main corrective effort. Larger Kp = faster response, but can overshoot and oscillate.
- **I (Integral)** = `Ki × Σ(error × dt)` — fixes steady-state error. Slowly adds up small persistent errors (e.g., robot never quite reaches exact heading).
- **D (Derivative)** = `Kd × (error - prev_error) / dt` — dampens overshoot. Acts as a brake when the robot is moving too fast toward the target.

**Error** = target − current. For turning: `error = target_heading − current_heading` (normalized to −180° to +180°).

### PID Tuning (Ziegler-Nichols method)

1. Set Ki = 0, Kd = 0
2. Increase Kp until the robot oscillates steadily (constant amplitude)
3. Note that Kp value as **Ku** (ultimate gain), note the oscillation period **Pu**
4. Apply: Kp = 0.6×Ku, Ki = 2×Kp/Pu, Kd = Kp×Pu/8

**Practical tuning tips:**
| Problem | Fix |
|---------|-----|
| Robot overshoots and oscillates | Increase Kd or decrease Kp |
| Robot moves too slowly | Increase Kp |
| Robot gets stuck and never reaches target | Increase Ki (small increments) |
| Robot jitters at the end | Too much Kp or Kd — try lowering Kd |

### PID for Driving to a Point

For `moveToPosition()`-style driving, PID controls both **heading** and **distance**:

```
// Heading PID (turn toward target)
heading_error = normalize(target_angle - current_heading)
turn_output = Kp_head × heading_error + Ki_head × Σheading_error + Kd_head × (heading_error - prev_heading_error)

// Distance PID (drive forward)
distance_error = target_distance - current_distance
drive_output = Kp_dist × distance_error + Ki_dist × Σdistance_error + Kd_dist × (distance_error - prev_distance_error)

// Final motor commands
left_motor  = drive_output - turn_output
right_motor = drive_output + turn_output
```

### PID for Pure Pursuit (curvature control)

Pure pursuit adds a **curvature PID** on top:

```
curvature_error = target_curvature - current_curvature
curvature_output = Kp_curv × curvature_error + Ki_curv × Σcurvature_error + Kd_curv × d(curvature_error)/dt

// Scale velocity by curvature output
velocity = base_velocity × (1 - |curvature_output| / max_curvature)
```

### Exit6PushBackVAI PID Code

The `goToObject()` / `moveToPosition()` code in Exit6PushBackVAI uses **VEX's built-in PID** via `Drivetrain.turnToHeading()` and `driveFor()`. VEX's smartdrive has an internal PID loop for both heading and distance.

For custom PID (e.g., when writing your own pure pursuit), the core loop looks like:

```cpp
double kp = 0.5, ki = 0.0, kd = 0.1;
double integral = 0, prev_error = 0;

while (true) {
    double error = target - current;
    integral += error * 0.02;        // dt ≈ 20ms loop time
    double derivative = (error - prev_error) / 0.02;
    double output = kp * error + ki * integral + kd * derivative;
    prev_error = error;

    // Apply to motors
    leftDrive.spin(fwd, output, rpm);
    rightDrive.spin(fwd, output, rpm);

    wait(20, msec);
}
```

### PID for Odometry/GPS (sensor fusion note)

When using GPS + odometry together, PID can help smooth the transition:

```
// Every ~100ms, GPS gives absolute position
// Between GPS updates, odometry gives relative position

if (gps_update_due) {
    gps_position = read_GPS()
    // Reset odometry accumulators to match GPS
    odometry.reset_to(gps_position)
    gps_valid = true
} else {
    // Use odometry for high-frequency updates
    position = odometry.get_position()
    gps_valid = false
}
```

This prevents odometry drift while keeping smooth updates between GPS readings.

---

## Field Coordinates

> ⚠️ **Verify field size for your season** — sources show different values. Your **Handling Commands Documentation** states **3600×3600mm** with Long Goals at x = ±1700mm. The **Exit6PushBackVAI** code uses **122cm** from center to wall. Confirm with the current game manual.

**From your Handling Commands doc (team 3177B):**
- Field: 3600×3600mm (360cm × 360cm)
- Center: (0, 0)
- Red Alliance Long Goal: x = −1700mm, y = 0
- Blue Alliance Long Goal: x = +1700mm, y = 0
- State machine: SEARCH → COLLECT → SCORE → repeat
- Config: `COLLECT_TARGET = 3` blocks before scoring run

---

## See Also
- [[robotics]] - General robotics notes
- [[vex-robotics]] - VEX programming basics
- [VEX AI Competition](https://www.roboticseducation.org/vex-ai-competition/) - Official VEX AI info
- [VEX AI Documentation](https://codeiq.vex.com) (requires school network access)
- [VEX Forum](https://www.vexforum.com) - Community discussions
