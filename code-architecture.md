# Code Architecture — 3177B VEX AI

## Two-Computer System

| Computer | Role | Language |
|----------|------|----------|
| **Jetson Nano** | YOLO inference + Pure pursuit + Navigation | Python (ROS 2) |
| **V5 Brain** | Motor control + State machine + Competition callbacks | C++ (VEXcode Pro) |

Communication: USB serial via VEX's built-in `ai::jetson` class.

---

## V5 Brain (C++)

File: `/Users/anthonychen/Documents/V5Example/ai_demo/src/main.cpp`

### Competition Template
```cpp
#include "vex_main.h"
#include "navigation.h"

vex::brain Brain;
vex::motor leftDrive[3] = {vex::motor(PORT1), vex::motor(PORT2), vex::motor(PORT3)};
vex::motor rightDrive[3] = {vex::motor(PORT4), vex::motor(PORT5), vex::motor(PORT6)};
vex::motor intake(PORT7);
vex::motor belt(PORT8);
vex::inertial Inertial(PORT9);
vex::rotation Tracker(PORT20);

ai::jetson jetson_comms;

void autonomous(void) {
    // State machine: SEARCH → COLLECT → DRIVE_TO_GOAL → SCORE → PARK
    State currentState = SEARCH;
    while (true) {
        AI_RECORD record;
        if (jetson_comms.get_data(&record)) {
            currentState = updateState(currentState, record);
        }
        wait(20, msec);
    }
}

void usercontrol(void) {
    // Driver control loop
}

int main() {
    Competition.autonomous(autonomous);
    Competition.drivercontrol(usercontrol);
    while (true) { wait(100, msec); }
}
```

### State Machine
```cpp
enum State { SEARCH, COLLECT, DRIVE_TO_GOAL, SCORE, PARK };

State updateState(State s, AI_RECORD& record) {
    switch (s) {
        case SEARCH:      return COLLECT;
        case COLLECT:     return DRIVE_TO_GOAL;
        case DRIVE_TO_GOAL: return SCORE;
        case SCORE:       return PARK;
        case PARK:        return PARK;
    }
}
```

### State Behaviors

| State | Behavior |
|-------|----------|
| SEARCH | Drive to collectible ball using `goToBall()` |
| COLLECT | Intake running, drive until ball count reached |
| DRIVE_TO_GOAL | Pure pursuit to nearest goal waypoint |
| SCORE | Back up, run belt to deposit balls |
| PARK | Drive to predefined park location |

---

## Jetson Nano (Python / ROS 2)

Location on Jetson: `~/catkin_ws/`

### detection_node.py
- Captures camera frames (OpenCV V4L2)
- Runs TensorRT YOLO inference (640×640 input, FP16)
- Publishes to `/detections` topic

### navigation_node.py
- Subscribes to `/detections`
- Runs pure pursuit algorithm
- Sends wheel velocity commands to V5 via serial

### pushback.launch
```xml
<launch>
    <node name="detection_node" pkg="pushback" type="detection_node.py" output="screen"/>
    <node name="navigation_node" pkg="pushback" type="navigation_node.py" output="screen"/>
</launch>
```

---

## Navigation Header

File: `navigation.h` (V5 C++)

Implements:
- **Pure Pursuit** with circle intersection lookahead
- **Signed curvature** for direction-aware turns
- **Slew rate limiting** (max Δ5 per step)
- **Path pruning** (skip segments behind closest point)
- **Tank steering** from curvature: `vLeft = vAvg × (2 + curv×W)/2`

### Key Struct
```cpp
struct Waypoint { float x, y, speed; };

struct PursuitResult {
    float curvature;
    float speed;
};
```

### Key Functions
| Function | Description |
|----------|-------------|
| `normalizeAngle(float a)` | Normalize to −180° to +180° |
| `circleIntersect(...)` | Circle intersection lookahead |
| `signedCurvature(...)` | Compute signed curvature |
| `tankFromCurvature(...)` | Convert curvature → left/right velocities |
| `followPath(...)` | Main pure pursuit loop |

---

## YOLO Model Info

| | |
|---|---|
| Input size | 640 × 640 |
| Precision | FP16 (TensorRT) |
| Classes | 5 (background, Red_Ball, Blue_Ball, Mobile_Goal, Heuristic_Zone) |
| Output shape | (1, 36, 20, 20) |
| Camera | USB, 640×480@30fps |

---

## Key Files

| File | Location | Purpose |
|------|----------|---------|
| `navigation.h` | `~/Documents/V5Example/ai_demo/include/` | Pure pursuit + PID |
| `main.cpp` | `~/Documents/V5Example/ai_demo/src/` | Competition template |
| `ai_functions.h` | VEX reference | OBJECT enum, AI_RECORD struct |
| `ai_functions.cpp` | VEX reference | findTarget, goToObject, moveToPosition |
| `detection_node.py` | `~/catkin_ws/src/pushback/` | YOLO inference |
| `navigation_node.py` | `~/catkin_ws/src/pushback/` | Pure pursuit on Jetson |
| `pushback.launch` | `~/catkin_ws/src/pushback/launch/` | ROS launch file |
