# YOLO Labels — Push Back 2025-2026

> From `labels.txt` on the Jetson Nano

---

## Classes

| ClassID | Label | Description |
|---------|-------|-------------|
| 0 | background | No object / empty detection |
| 1 | Red_Ball | Red collectible ball |
| 2 | Blue_Ball | Blue collectible ball |
| 3 | Mobile_Goal | Scoring mobile goal |
| 4 | Heuristic_Zone | Heuristic/detection zone (non-object) |

---

## Detection Array

```cpp
struct DETECTION_OBJECT {
    float mapLocation[3];  // x, y, z in METERS
    int classID;          // 0–4
    float probability;     // confidence 0.0–1.0
};
```

---

## Using Detections in Code

```cpp
// Iterate all detections
for (int i = 0; i < record.num_detections; i++) {
    auto& d = record.detections[i];

    // Skip low confidence or background
    if (d.probability < 0.5f) continue;
    if (d.classID == 0) continue;

    // Convert to cm
    float x_cm = d.mapLocation[0] * 100.0f;
    float y_cm = d.mapLocation[1] * 100.0f;

    switch (d.classID) {
        case 1: /* Red_Ball */    break;
        case 2: /* Blue_Ball */   break;
        case 3: /* Mobile_Goal */ break;
        case 4: /* Heuristic_Zone */ break;
    }
}
```

---

## Finding Specific Objects

```cpp
DETECTION_OBJECT* findClosest(AI_RECORD& rec, int classID) {
    DETECTION_OBJECT* best = nullptr;
    float minDist = 1e9f;

    for (int i = 0; i < rec.num_detections; i++) {
        auto& d = rec.detections[i];
        if (d.classID != classID) continue;
        if (d.probability < 0.5f) continue;

        float dist = hypotf(d.mapLocation[0], d.mapLocation[1]);
        if (dist < minDist) {
            minDist = dist;
            best = &d;
        }
    }
    return best;
}

// Usage:
DETECTION_OBJECT* redBall = findClosest(record, 1);  // Red_Ball
DETECTION_OBJECT* blueBall = findClosest(record, 2); // Blue_Ball
DETECTION_OBJECT* goal = findClosest(record, 3);     // Mobile_Goal
```
