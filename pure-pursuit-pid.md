# Pure Pursuit, PID, and Odometry — Plain English Guide

> Written for: Anthony (6th grade, Team 3177B)
> Level: Beginner to Intermediate

---

## Table of Contents

1. [What Is a Robot Navigation System?](#what-is-a-robot-navigation-system)
2. [Odometry — How the Robot Knows Where It Is](#odometry--how-the-robot-knows-where-it-is)
3. [PID Control — How the Robot Moves Exactly Where You Want](#pid-control--how-the-robot-moves-exactly-where-you-want)
4. [Pure Pursuit — How the Robot Follows a Path](#pure-pursuit--how-the-robot-follows-a-path)
5. [How It All Fits Together](#how-it-all-fits-together)

---

## What Is a Robot Navigation System?

Before we talk about fancy algorithms, let's answer the big question:

**How does a robot drive somewhere?**

The answer has 3 parts:

1. **Where am I?** ← odometry
2. **Where do I want to go?** ← you (or the computer) decide
3. **How do I get there?** ← PID + pure pursuit

Think of it like giving someone directions:

| Question | Robot equivalent |
|----------|-----------------|
| "Where are you?" | Odometry (tracking wheel + inertial sensor) |
| "Where is the ball?" | YOLO detection from camera |
| "How do you get there?" | PID for turning, PID for driving |
| "What path do you follow?" | Pure pursuit |

---

## Odometry — How the Robot Knows Where It Is

### The Short Version

Odometry is just counting wheel rotations to figure out how far you've traveled. Your robot has a **tracking wheel** (the small 2" omni wheel) that rolls along the floor and tells the V5 brain: "you've moved X inches."

### Why Do You Need It?

GPS tells you absolute position on the field. But GPS updates slowly (~10-15 times per second) and has ~1-3 cm error. The tracking wheel updates much faster (~50-100 times per second) and is more precise for short distances.

You use **both**:
- **GPS** → absolute position (x, y on the field)
- **Tracking wheel + inertial** → precise movement tracking

### How Odometry Works (Simple Math)

Your robot's brain constantly runs this:

```
distance_traveled = (tracking_wheel_degrees / 360) × wheel_circumference
x += distance_traveled × cos(current_heading)
y += distance_traveled × sin(current_heading)
```

**Example:**
- Tracking wheel rotates 90 degrees
- Wheel circumference = π × 2.0" = 6.28"
- Distance = (90/360) × 6.28" = 1.57"
- Robot heading = 45°
- x += 1.57" × cos(45°) = 1.11"
- y += 1.57" × sin(45°) = 1.11"

After many updates, the robot knows its exact (x, y) position on the field.

### Your Robot's Numbers

| Sensor | Value |
|--------|-------|
| Tracking wheel diameter | 2.0 inches |
| Drive wheel diameter | 3.25 inches |
| Track width (distance between left and right drive wheels) | 12.0 inches (304.8 mm) |
| Inertial sensor | PORT 7 — tells you which direction you're facing |
| Tracking wheel sensor | PORT 20 |

**Key formulas:**

```
Tracking wheel:    distance_per_degree = (π × 2.0") / 360 = 0.01745 in/deg
Drive wheel:       distance_per_degree = (π × 3.25") / 360 = 0.0284 in/deg
Full rotation:     360 degrees
```

### What the Inertial Sensor Does

The inertial sensor (IMU) measures:
- **Heading** — which direction the robot is facing (0° to 360°)
- **Rotation rate** — how fast it's turning (deg/s)

This is crucial because you need to know which direction the robot is pointing to update x and y correctly. Without it, you'd only know distance traveled, not direction.

### Why Not Just Use GPS?

GPS is great for absolute position, but:
- Updates slowly (10-15 Hz)
- Has 1-3 cm error
- Needs field strips to work

Odometry:
- Updates fast (50-100 Hz)
- Very accurate for short distances
- Works anywhere

**Best approach: GPS + Odometry together.**
Use GPS for absolute position, use odometry for smooth, fast updates between GPS readings.

---

## PID Control — How the Robot Moves Exactly Where You Want

### The Problem

If you tell a motor to spin at 50% power, the robot doesn't immediately jump to 50% speed. It accelerates. And if you tell it to stop, it doesn't stop instantly — it decelerates. This makes precise movement hard.

**Without PID:** Robot overshoots, oscillates back and forth, never settles exactly where you want.

**With PID:** Robot smoothly accelerates to the right speed, slows down as it approaches the target, and settles exactly where you want.

### The PID Formula

Don't panic — it's simpler than it looks:

```
output = Kp × error + Ki × integral + Kd × derivative
```

| Letter | Name | What it does |
|--------|------|-------------|
| **P** | Proportional | "You're off by X — turn proportionately to X" |
| **I** | Integral | "You've been off for a while — add up all the small errors" |
| **D** | Derivative | "You're getting close fast — start braking" |

### What "Error" Means

**Error = target − current**

If you want to turn to 90° and you're at 45°:
- Error = 90° − 45° = 45°
- Robot turns hard

If you're at 85°:
- Error = 90° − 85° = 5°
- Robot turns gently

If you're at 90°:
- Error = 0°
- Robot stops turning

### The Three Parts Explained

**P (Proportional) — The Main Driver**
- The bigger the error, the bigger the response
- Kp = 1.0 → 10° error → 10% motor power
- Kp = 1.0 → 45° error → 45% motor power
- Too high Kp → robot oscillates (overshoots, comes back, overshoots)
- Too low Kp → robot is sluggish

**I (Integral) — Fixes the Small Persistent Errors**
- If the robot is stuck 2° away from target and P isn't enough to overcome friction
- I slowly adds up all the tiny errors over time
- Eventually pushes the robot the last bit to the exact target
- Too much I → robot oscillates (keeps overshooting by small amounts)

**D (Derivative) — The Brake**
- Measures how fast the error is changing
- If robot is approaching target too fast, D applies the brakes
- Prevents overshoot
- Too much D → robot stops moving too early
- Too little D → robot overshoots

### Tuning PID — The Simple Way

Start with these values and adjust:

| Parameter | Start with | Adjust if... |
|-----------|-----------|-------------|
| Kp | 0.5 | Too slow → increase. Oscillates → decrease. |
| Ki | 0.0 | Robot gets close but never exact → increase very slightly |
| Kd | 0.1 | Robot overshoots → increase. Too sluggish → decrease. |

**The oscillation test:**
1. Set Ki = 0, Kd = 0
2. Increase Kp until the robot oscillates (来回摆动) steadily
3. Back off Kp until it stops oscillating
4. Add a little Kd to prevent overshoot

### PID for Turning vs. Driving

**Turning PID** (turn the robot to face a direction):
```
heading_error = target_heading − current_heading
// normalize to −180° to +180° so robot turns the short way
turn_output = Kp × heading_error + Kd × d(heading_error)/dt
left_motor  = +turn_output
right_motor = −turn_output
```

**Driving PID** (drive forward a certain distance):
```
distance_error = target_distance − current_distance
drive_output = Kp × distance_error + Ki × Σ(distance_error) + Kd × d(distance_error)/dt
left_motor  = drive_output
right_motor = drive_output
```

### PID in Real Life — Driving to a Ball

When your robot drives to collect a ball:

1. **Calculate angle to ball** (from camera)
2. **Turn PID** → spin in place until facing the ball
3. **Drive PID** → drive forward until close enough
4. **Intake** → spin intake motors to grab the ball

Each step uses PID to move precisely. Without it, the robot would overshoot the ball, miss it, have to correct, overshoot again — wasting time and looking jerky.

---

## Pure Pursuit — How the Robot Follows a Path

### The Problem with "Turn and Drive"

The simple approach (used in Exit6PushBackVAI's `moveToPosition()`):
1. Turn to face the target
2. Drive forward
3. Stop, turn again
4. Drive more

This works, but:
- Robot stops between waypoints
- Jerky, not smooth
- Bad for curves
- Slow overall

### Pure Pursuit — The Better Way

Pure pursuit is an algorithm that makes the robot **continuously curve** toward the path while driving forward. It never stops to "turn and drive" — it just smoothly follows the path like a car following a curved road.

**The core idea:**
1. Robot has a list of waypoints (x, y positions on the field)
2. Robot picks a **lookahead point** — a spot ahead on the path
3. Robot steers toward that lookahead point while driving forward
4. As the robot moves, the lookahead point moves too
5. Result: smooth, continuous curving motion

### The Lookahead Circle

Imagine you're the robot. You look ahead on the path and find a point that's a certain distance away from you — this is your **lookahead distance** (usually 6-24 inches).

```
         Waypoints (path)
             ● ● ●
           ●         ●
    Robot ●     ⭕    ← lookahead point (on the circle)
              \      ← robot steers toward this point
               \
                v
```

The **lookahead circle** — a circle centered on the robot with radius = lookahead distance — tells the robot where to aim.

### The Math (Simplified)

For each loop (~20-50 times per second):

```
1. Get current robot position (x, y) and heading (θ) from odometry
2. Find the closest point on the path
3. Find the FIRST path point that is ≥ lookahead_distance ahead of the closest point
4. Calculate how curvy the path needs to be to reach that point
5. Apply curvature to left and right wheel speeds
6. Send commands to motors
```

**The curvature formula (don't memorize — understand):**

```
L = distance from robot to lookahead point
curvature = 2 × perpendicular_distance / L²
```

This gives you how sharp the turn should be. Then:

```
left_wheel_speed  = robot_speed × (1 + curvature × track_width / 2)
right_wheel_speed = robot_speed × (1 − curvature × track_width / 2)
```

- Curving left? Left wheel goes faster.
- Curving right? Right wheel goes faster.
- Going straight? Both equal.

### Why Pure Pursuit Is Better

| Simple Turn-and-Drive | Pure Pursuit |
|----------------------|--------------|
| Stops at each waypoint | Never stops |
| Jerky, robotic movement | Smooth, natural curves |
| Bad for curves | Handles any curve |
| Slower overall | Faster and more efficient |
| Good for straight lines | Good for everything |

### Tuning Pure Pursuit

| Parameter | What it does | Start with | Adjust |
|-----------|-------------|-----------|--------|
| **Lookahead distance** | How far ahead the robot looks | 12 inches | Larger = smoother but wider turns. Smaller = tighter but jerkier. |
| **Robot speed** | How fast it drives | 30 in/s | Faster = less time but more overshoot. Slower = more precise. |
| **Track width** | Distance between left/right wheels | 12.0 inches | Affects turning sharpness. Measure your robot. |

**Lookahead too small?** Robot curves too sharply, oscillates.
**Lookahead too large?** Robot drives past turns before steering into them.

### Example: Driving to Three Balls

Say there are 3 balls on the field. You want to collect all of them.

**With Turn-and-Drive:**
1. Turn to ball 1, drive to ball 1
2. Stop, turn to ball 2, drive to ball 2
3. Stop, turn to ball 3, drive to ball 3

**With Pure Pursuit:**
1. Define path: [start → ball1 → ball2 → ball3]
2. Let pure pursuit follow the whole path
3. Robot smoothly curves from start through all balls without stopping

---

## How It All Fits Together

### The Full System

```
Camera → YOLO (on Jetson) → detects balls/goals → sends to V5
                                                       ↓
Odometry (tracking wheel + inertial) → tells V5 where robot is
                                                       ↓
Pure Pursuit (on Jetson or V5) → plans path to target
                                                       ↓
PID (on V5) → turns and drives motors to follow that path
                                                       ↓
Motors → robot moves
```

### Roles of Each Component

| Component | Role |
|-----------|------|
| **Camera** | Sees balls and goals, tells the robot what's out there |
| **YOLO (Jetson)** | Processes camera image, identifies objects |
| **Tracking wheel + inertial** | Tracks where the robot is and which way it's facing |
| **Pure pursuit** | Plans a smooth path through the waypoints |
| **PID** | Executes the path — turns smoothly, drives the right distance |
| **Motors** | Actually move the robot |

### What Your Code Does

**On the Jetson (Python):**
1. `detection_node.py` — camera → YOLO → finds balls → sends positions to V5
2. `navigation_node.py` — pure pursuit path planning → sends wheel speed commands to V5

**On the V5 (C++):**
1. Receives ball positions from Jetson
2. Runs state machine: SEARCH → COLLECT → SCORE → repeat
3. For each state, decides where to go
4. Sends odometry data back to Jetson
5. Receives wheel commands from Jetson
6. Applies PID to turn/drive motors to hit target velocities

### The Key Insight

- **Jetson does the "thinking"** — it has more processing power, runs YOLO and pure pursuit
- **V5 does the "muscle"** — it directly controls motors, reads sensors fast
- **They talk via serial** — the Jetson sends target positions, the V5 sends where it actually is

This is exactly what Team 955R does — external computer handles the math, V5 handles the motors.

---

## Quick Reference

### Odometry Formulas

```
# Tracking wheel distance per degree
dist_per_deg_tracker = (π × 2.0") / 360 = 0.01745 in/deg

# Drive wheel distance per degree
dist_per_deg_drive = (π × 3.25") / 360 = 0.0284 in/deg

# Update x, y from tracking wheel
x += dist_traveled × cos(heading)
y += dist_traveled × sin(heading)
```

### PID Formula

```
output = Kp × (target − current) + Ki × Σ(target − current) + Kd × d(target − current)/dt
```

Start: Kp=0.5, Ki=0.0, Kd=0.1

### Pure Pursuit Parameters

| Parameter | Your robot's value | Notes |
|-----------|-------------------|-------|
| Lookahead distance | 10-16 inches | Start with 12" |
| Robot speed | 20-40 in/s | Start with 30 in/s |
| Track width | 12.0 inches | Measure: center of left wheel to center of right wheel |

### Normalizing Angles

Always normalize angles to −180° to +180° so the robot turns the shortest way:

```
normalize(angle):
  while angle > 180:  angle -= 360
  while angle < -180: angle += 360
  return angle
```

---

## See Also

- [[ai-pushback]] — VEX AI Push Back overview, code architecture, resources
- [[robotics]] — General robotics concepts
