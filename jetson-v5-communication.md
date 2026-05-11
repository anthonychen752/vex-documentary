# Jetson Nano ↔ V5 Communication

> Uses VEX's built-in `ai::jetson` class — NOT a custom serial parser.

---

## Key Principle

**Use VEX's built-in `ai::jetson` class.** Do NOT write a custom serial protocol parser. The `ai::jetson` class handles all protocol details internally (sync bytes, CRC, packet framing).

From the Exit6PushBackVAI VEX reference code:
```cpp
// In main.cpp:
ai::jetson jetson_comms;

// In autonomous loop:
AI_RECORD record;
while (true) {
    if (jetson_comms.get_data(&record)) {
        // record.mapLocation, record.classID, record.probability available
    }
    // Or request a fresh detection:
    // jetson_comms.request_map();
}
```

---

## The `ai::jetson` Class (from VEX reference)

### Constructor
```cpp
ai::jetson variable_name;  // uses default port (PORT1 or similar)
```

### Key Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `get_data(AI_RECORD*)` | bool | Get latest detection from Jetson |
| `request_map()` | void | Request a new detection frame |
| `get_position()` | position | (if supported) current robot position |

### The `AI_RECORD` Struct

```cpp
struct AI_RECORD {
    DETECTION_OBJECT detections[50];  // up to 50 detections
    int num_detections;
};

struct DETECTION_OBJECT {
    float mapLocation[3];  // x, y, z in METERS (VEX units)
    int classID;          // 0=background, 1=Red_Ball, 2=Blue_Ball,
                          //           3=Mobile_Goal, 4=Heuristic_Zone
    float probability;     // confidence 0.0–1.0
};
```

### Class ID Reference

| ClassID | Name |
|---------|------|
| 0 | background |
| 1 | Red_Ball |
| 2 | Blue_Ball |
| 3 | Mobile_Goal |
| 4 | Heuristic_Zone |

---

## Protocol (Handled by ai::jetson)

> **DO NOT IMPLEMENT THIS YOURSELF.** The `ai::jetson` class handles it.

From the Jetson's `V5Comm.py`:
- **Sync bytes:** `0xAA 0x55 0xCC 0x33`
- **Format:** sync → length → payload → CRC32
- **Important:** mapLocation is in **meters** — convert to cm before use with field coordinates

---

## What the Jetson Sends

The Jetson's `pushback.py` runs YOLO inference and sends detections via USB serial:

```
[Sync: 0xAA 0x55 0xCC 0x33]
[Length: N bytes]
[Payload: x, y, classID, probability × N detections]
[CRC32]
```

The V5 brain receives via `ai::jetson` and populates `DETECTION_OBJECT` array.

---

## What the Jetson Receives

The Jetson's `model_backend.py` receives nothing from V5 — it just sends detections. The Jetson runs pure pursuit on its own.

However, the ROS `navigation_node.py` on the Jetson:
1. Gets detections from YOLO
2. Runs pure pursuit
3. Sends wheel velocity commands to V5 via serial

---

## Coordinate System

**Critical:** `DETECTION_OBJECT.mapLocation` is in **meters**. Convert:

```
x_cm = mapLocation[0] * 100.0
y_cm = mapLocation[1] * 100.0
```

Field coordinates are in cm (path.jerryio.com uses cm).

---

## Jetson ROS 2 Nodes

Location: `~/catkin_ws/` (built on Jetson at `~/catkin_ws/`)

### detection_node.py
- Subscribes to camera
- Runs YOLO (TensorRT FP16)
- Publishes detections to `/detections` topic

### navigation_node.py
- Subscribes to `/detections`
- Runs pure pursuit
- Sends wheel commands to V5 via serial

### launch file: `pushback.launch`
- Starts both nodes
- Handles camera and serial port config

---

## Serial Connection

| | |
|---|---|
| V5 side | USB serial `/dev/serial1` (or PORT1) |
| Jetson side | `/dev/ttyACM0` or similar |
| Protocol | Handled by `ai::jetson` class |

> **Do NOT use VEXlink** — that's V5↔V5 only. Jetson↔V5 uses USB serial or the ai::jetson class which wraps it.
