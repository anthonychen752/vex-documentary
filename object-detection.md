# Object Detection Pipeline — 3177B

> YOLO on Jetson Nano → USB camera → detections to V5

---

## Overview

```
USB Camera (640×480@30fps)
    ↓
Jetson Nano (OpenCV V4L2 capture)
    ↓
YOLO v8 (TensorRT FP16 inference)
    ↓
Detection array → Serial → V5 via ai::jetson
```

---

## Camera

| | |
|---|---|
| Type | USB webcam (Logitech or equivalent) |
| Resolution | 640 × 480 |
| FPS | 30 |
| Interface | V4L2 (Video4Linux2) on Jetson |
| Connection | USB to Jetson Nano |

---

## YOLO Model

| | |
|---|---|
| Framework | YOLO (custom trained for Push Back) |
| Input size | 640 × 640 |
| Precision | FP16 (TensorRT) |
| Output | (1, 36, 20, 20) tensor |

The output tensor is reshaped to `(20, 20, 36)` where 36 = 4 (bbox) + 1 (obj conf) + num_classes.

---

## Class Labels

| ClassID | Name | Description |
|---------|------|-------------|
| 0 | background | No detection |
| 1 | Red_Ball | Red collectible ball |
| 2 | Blue_Ball | Blue collectible ball |
| 3 | Mobile_Goal | Scoring goal |
| 4 | Heuristic_Zone | Detection zone (non-object) |

---

## Detection Output → V5

Each detection from YOLO is packed into a `DETECTION_OBJECT` struct:

```cpp
struct DETECTION_OBJECT {
    float mapLocation[3];  // x, y, z in METERS
    int classID;          // 0-4
    float probability;     // 0.0 to 1.0
};
```

### ⚠️ Units: METERS (not cm!)

```cpp
// On V5 side — convert to cm:
float x_cm = record.detections[i].mapLocation[0] * 100.0f;
float y_cm = record.detections[i].mapLocation[1] * 100.0f;
```

---

## Jetson Detection Node (detection_node.py)

```python
# Simplified flow:
while True:
    frame = camera.read()           # V4L2 capture
    results = model.run(frame)      # YOLO inference
    for det in results:
        send_to_v5(det)              # Serial write
```

Key details from `pushback.py`:
- Uses OpenCV V4L2 (`cv2.VideoCapture(0, cv2.CAP_V4L2)`)
- Preprocessing: letterbox resize to 640×640
- Postprocessing: filter by confidence threshold

Key details from `model_backend.py`:
- TensorRT FP16 engine
- Input: (1, 3, 640, 640)
- Output: (1, 36, 20, 20)

---

## Filter Logic (on V5)

```cpp
// Only use high-confidence detections
for (int i = 0; i < record.num_detections; i++) {
    if (record.detections[i].probability < 0.5f) continue;
    if (record.detections[i].classID == 0) continue; // background

    // Use this detection
    processDetection(record.detections[i]);
}
```

---

## Finding Target Objects

```cpp
// Find closest ball of a given class
DETECTION_OBJECT* findClosestBall(AI_RECORD& record, int classID) {
    DETECTION_OBJECT* closest = nullptr;
    float minDist = 99999;

    for (int i = 0; i < record.num_detections; i++) {
        if (record.detections[i].classID != classID) continue;
        if (record.detections[i].probability < 0.5f) continue;

        float dx = record.detections[i].mapLocation[0] * 100 - robotX;
        float dy = record.detections[i].mapLocation[1] * 100 - robotY;
        float dist = sqrtf(dx*dx + dy*dy);

        if (dist < minDist) {
            minDist = dist;
            closest = &record.detections[i];
        }
    }
    return closest;
}
```
