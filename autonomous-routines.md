# Autonomous Routines — 3177B Push Back

## State Machine

```
SEARCH → COLLECT → DRIVE_TO_GOAL → SCORE → PARK
  ↑                                        |
  └────────────────────────────────────────┘
              (repeat loop)
```

### State Descriptions

| State | Trigger | Action |
|-------|---------|--------|
| **SEARCH** | Match start | Drive toward nearest detected ball |
| **COLLECT** | Ball in range | Run intake, drive through ball cluster |
| **DRIVE_TO_GOAL** | Ball count reached | Pure pursuit to nearest goal waypoint |
| **SCORE** | At goal | Back up, run belt to deposit balls |
| **PARK** | Score complete | Drive to predefined park location |

---

## Goal Waypoints (3177B)

```cpp
Waypoint goalWaypoints[] = {
    {-70, 120,  50},  // NW corner
    { 70, 120,  50},  // NE corner
    {-70,-120,  50},  // SW corner
    { 70,-120,  50},  // SE corner
};
```

---

## Ball Collection (Sweep Path)

> Ball sweep waypoints: TBD — export from path.jerryio.com

The sweep path covers the field to collect balls before scoring. Placeholder waypoints are used until the actual field layout is confirmed.

---

## SEARCH State

```cpp
case SEARCH: {
    // Find closest ball using Jetson detections
    DETECTION_OBJECT* target = findClosestBall(record);
    if (target != nullptr) {
        // Move toward ball
        goToBall(target);
    } else {
        // Sweep: drive in arc to find balls
        Drivetrain.drive(arc, 30, rpm);
    }
    break;
}
```

---

## COLLECT State

```cpp
case COLLECT: {
    // Run intake while driving
    intake.spin(fwd, 100, pct);
    belt.spin(fwd, 100, pct);
    Drivetrain.drive(fwd, 50, rpm);

    // Check if ball collected (sensor or count)
    if (ballCount >= COLLECT_TARGET) {
        intake.stop();
        belt.stop();
        return DRIVE_TO_GOAL;
    }
    break;
}
```

---

## DRIVE_TO_GOAL State

```cpp
case DRIVE_TO_GOAL: {
    // Pure pursuit to nearest goal
    int closest = findClosestGoal(robotX, robotY, goalWaypoints);
    Waypoint target = goalWaypoints[closest];

    PursuitResult r = followPath(robotX, robotY, robotTheta,
                                  pathToGoal, target.speed);

    // Apply tank velocities
    tankFromCurvature(r.curvature, r.speed);

    if (distanceTo(robotX, robotY, target.x, target.y) < ARRIVE_THRESHOLD) {
        return SCORE;
    }
    break;
}
```

---

## SCORE State

```cpp
case SCORE: {
    // Back up from goal
    Drivetrain.driveFor(-30, cm, 20, rpm);

    // Run belt to deposit
    belt.spin(fwd, 70, pct);
    wait(2, sec);
    belt.stop();

    // Pivot away from goal
    Drivetrain.turnTo(90, deg);
    return SEARCH;  // restart loop
}
```

---

## PARK State

```cpp
case PARK: {
    // Drive to predefined park location
    Waypoint park = {-100, -100, 30};
    PursuitResult r = followPath(robotX, robotY, robotTheta,
                                  {}, park.speed);
    tankFromCurvature(r.curvature, r.speed);

    if (distanceTo(robotX, robotY, park.x, park.y) < ARRIVE_THRESHOLD) {
        Drivetrain.stop();
    }
    break;
}
```

---

## Configuration Constants

```cpp
const int COLLECT_TARGET = 3;      // balls before scoring
const float ARRIVE_THRESHOLD = 10.0; // cm — considered "arrived"
const float TURN_SPEED = 30;        // rpm
const float DRIVE_SPEED = 50;      // rpm
const float INTAKE_SPEED = 100;    // pct
const float BELT_SPEED = 70;       // pct
```

---

## Key Helper Functions

| Function | Purpose |
|----------|---------|
| `findClosestBall(record)` | Find nearest ball from detection array |
| `findClosestGoal(x, y, goals[])` | Find nearest goal from waypoint list |
| `distanceTo(x1, y1, x2, y2)` | Euclidean distance |
| `goToBall(target)` | Turn + drive toward ball |
| `followPath(x, y, theta, path[], speed)` | Pure pursuit |
| `tankFromCurvature(curv, vAvg)` | Convert curvature → motor speeds |
