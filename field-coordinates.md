# Field Coordinates — path.jerryio.com

> Field size: 3690 × 3690 mm (369 × 369 cm)
> Origin: Center of field (−184.5 to +184.5 cm)

---

## Coordinate System

| | |
|---|---|
| Unit | Centimeters (cm) |
| Origin | Field center (0, 0) |
| X-axis | East (positive = east of center) |
| Y-axis | North (positive = north of center) |
| 0° heading | North (faces +Y direction) |

---

## path.jerryio.com Usage

1. Open [path.jerryio.com](https://path.jerryio.com)
2. Select V5RC 2026 — Push Back field
3. Click to place waypoints
4. Export waypoint list

### Export Format (per line)
```
x,y,speed{,heading}
```

Example:
```
0,0,50
-70,120,50
70,120,50
-70,-120,50
70,-120,50
```

---

## 3177B Goal Waypoints

| Location | Coordinates (cm) |
|----------|----------------|
| Corner goal NW | −70, 120 |
| Corner goal NE | 70, 120 |
| Corner goal SW | −70, −120 |
| Corner goal SE | 70, −120 |

---

## Field Reference Points

| Feature | Coordinates (cm) |
|---------|----------------|
| Center | 0, 0 |
| Field edge (E) | 184.5, 0 |
| Field edge (W) | −184.5, 0 |
| Field edge (N) | 0, 184.5 |
| Field edge (S) | 0, −184.5 |
| Long goal (Red) | −170, 0 |
| Long goal (Blue) | 170, 0 |

---

## Converting mapLocation to Field Coordinates

From `DETECTION_OBJECT.mapLocation` (meters → cm):
```cpp
float x_cm = record.detections[i].mapLocation[0] * 100.0f;
float y_cm = record.detections[i].mapLocation[1] * 100.0f;
int classID = record.detections[i].classID;
```

---

## Waypoint File Format (for pure pursuit)

In the C++ `navigation.h`, waypoints are stored as:
```cpp
struct Waypoint { float x, y, speed; };

// Example:
Waypoint goals[] = {
    {-70, 120, 50},
    { 70, 120, 50},
    {-70,-120, 50},
    { 70,-120, 50},
};
```

Speed is in cm/s (or arbitrary units depending on implementation).
