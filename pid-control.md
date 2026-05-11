# PID Control

> Proportional-Integral-Derivative — makes the robot move precisely to a target.

---

## The Problem

Motor at 50% power doesn't instantly mean 50% speed. The robot **accelerates** and **decelerates**, causing overshoot and oscillation.

**Without PID:** overshoot → correct → overshoot again → never settles.
**With PID:** smoothly accelerates, slows as it approaches, settles exactly.

---

## The Formula

```
output = Kp × error + Ki × ∫error + Kd × d(error)/dt
```

| Letter | Name | What it does |
|--------|------|-------------|
| **P** | Proportional | "You're off by X — turn proportionately to X" |
| **I** | Integral | "You've been off for a while — add up all small errors" |
| **D** | Derivative | "You're approaching fast — start braking" |

**Error = target − current**

---

## The Three Parts

### P — The Main Driver
- Bigger error → bigger response
- Kp = 1.0, error = 10° → 10% motor power
- Too high Kp → oscillates (overshoots back and forth)
- Too low Kp → sluggish

### I — Fixes Steady-State Error
- Adds up all small persistent errors over time
- Fixes cases where P alone can't quite reach the target (friction)
- Too much Ki → small persistent oscillations

### D — The Brake
- Measures how fast error is changing
- If error is shrinking fast, D slows the robot to prevent overshoot
- Too much Kd → robot stops too early
- Too little Kd → robot overshoots

---

## Tuning Guide

Start with these and adjust:

| Param | Start | Adjust if... |
|-------|-------|-------------|
| Kp | 0.5 | Too slow → increase. Oscillates → decrease. |
| Ki | 0.0 | Gets close but not exact → increase very slightly |
| Kd | 0.1 | Overshoots → increase. Too sluggish → decrease. |

### Oscillation Test
1. Set Ki = 0, Kd = 0
2. Increase Kp until robot oscillates steadily
3. Back off Kp until it stops
4. Add Kd to prevent overshoot

---

## Turning PID

Controls robot heading (how much to spin):

```cpp
float error = targetHeading - currentHeading;
error = normalizeAngle(error);  // -180 to +180

// P term
float P = kp * error;

// I term
integral += error * dt;
float I = ki * integral;

// D term
float derivative = (error - prevError) / dt;
float D = kd * derivative;

float output = P + I + D;
prevError = error;

// Tank steering: opposite signs for left/right
leftMotor  = output;
rightMotor = -output;
```

---

## Driving PID

Controls forward/backward distance:

```cpp
float error = targetDistance - currentDistance;

// P
float P = kp * error;

// I
integral += error * dt;
float I = ki * integral;

// D
float derivative = (error - prevError) / dt;
float D = kd * derivative;

float output = P + I + D;
prevError = error;

// Both motors same direction
leftMotor  = output;
rightMotor = output;
```

---

## Driving to a Point (Combined)

Both heading and distance PID together:

```cpp
// Heading PID → turning effort
float headingError = targetAngle - currentAngle;
headingError = normalizeAngle(headingError);
float turnOut = kp_h * headingError + kd_h * dHeadingError/dt;

// Distance PID → driving effort
float distError = targetDist - currentDist;
float driveOut = kp_d * distError + ki_d * integralDist + kd_d * dDistError/dt;

// Combine
leftMotor  = driveOut - turnOut;
rightMotor = driveOut + turnOut;
```

---

## Normalizing Angles

Always normalize to −180° to +180° so robot turns the shortest way:

```cpp
float normalizeAngle(float a) {
    while (a > 180) a -= 360;
    while (a < -180) a += 360;
    return a;
}
```

---

## PID in Pure Pursuit

Pure pursuit also benefits from PID on curvature:

```cpp
// Curvature PID
float curvError = targetCurvature - currentCurvature;
float curvOut = kp_c * curvError + kd_c * dCurvError/dt;

// Scale velocity by curvature output
velocity = baseVelocity * (1 - fabs(curvOut) / maxCurvature);
```

---

## Ziegler-Nichols Method (Optional)

More precise tuning:

1. Set Ki = 0, Kd = 0
2. Increase Kp until robot oscillates steadily → note this Kp as **Ku**
3. Note the oscillation period **Pu**
4. Apply: Kp = 0.6×Ku, Ki = 2×Kp/Pu, Kd = Kp×Pu/8

Best for well-tuned mechanical systems — the oscillation test above is usually sufficient.
