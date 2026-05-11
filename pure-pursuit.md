# Pure Pursuit Navigation

> Based on Enoch's lemlib improvements: circle intersection lookahead + signed curvature + slew rate limiting.

---

## Core Concept

Pure pursuit makes the robot smoothly follow a list of waypoints by:
1. Finding the **lookahead point** on the path
2. Computing the **curvature** needed to reach it
3. Applying left/right wheel speeds based on that curvature

---

## Circle Intersection Lookahead

Instead of finding the closest point and searching forward, pure pursuit draws a **circle** of radius `LOOKAHEAD_DIST` around the robot and finds where the path intersects it.

```cpp
// Given: robot at (x, y), path segments [p1→p2→p3...], lookahead distance L
// Find: first path segment where the lookahead circle intersects

int findLookaheadIndex(float x, float y, const Waypoint path[], int len, float L) {
    int closest = findClosestPoint(x, y, path, len);
    for (int i = closest; i < len - 1; i++) {
        if (circleIntersectsSegment(x, y, path[i], path[i+1], L))
            return i + 1;  // return the far point of the intersecting segment
    }
    return len - 1;  // last point
}

bool circleIntersectsSegment(float cx, float cy, Waypoint p1, Waypoint p2, float r) {
    // Check if distance from robot (cx,cy) to segment p1-p2 is ≤ r
    float dx = p2.x - p1.x, dy = p2.y - p1.y;
    float fx = p1.x - cx, fy = p1.y - cy;
    float a = dx*dx + dy*dy;
    float b = 2*(fx*dx + fy*dy);
    float c = fx*fx + fy*fy - r*r;
    float discriminant = b*b - 4*a*c;
    if (discriminant < 0) return false;

    float t1 = (-b - sqrtf(discriminant)) / (2*a);
    float t2 = (-b + sqrtf(discriminant)) / (2*a);

    // Segment intersection exists if t in [0,1] for at least one root
    return (t1 >= 0 && t1 <= 1) || (t2 >= 0 && t2 <= 1);
}
```

---

## Signed Curvature

Curvature tells you how sharp a turn is. **Signed** curvature also tells you which direction:

```
curvature > 0 → turn LEFT
curvature < 0 → turn RIGHT
curvature = 0 → go STRAIGHT
```

```cpp
float signedCurvature(float cx, float cy, float theta,
                      Waypoint lookahead, float L, float w) {
    // Transform lookahead point to robot's local frame
    float dx = lookahead.x - cx;
    float dy = lookahead.y - cy;
    float local_x = dx * cosf(theta) + dy * sinf(theta);
    float local_y = -dx * sinf(theta) + dy * cosf(theta);

    // Signed curvature
    float curv = 2.0f * local_y / (L * L);
    return curv;
}
```

Where:
- `cx, cy` = robot position
- `theta` = robot heading (radians)
- `L` = distance to lookahead point
- `w` = track width

---

## Path Pruning

Skip path segments that are behind the robot:

```cpp
int prunePath(const Waypoint path[], int len, int startIdx, float x, float y) {
    for (int i = startIdx; i < len; i++) {
        float dx = path[i].x - x;
        float dy = path[i].y - y;
        float dist = sqrtf(dx*dx + dy*dy);
        if (dist > 3.0f) return i;  // skip if very close
    }
    return startIdx;
}
```

---

## Tank Steering from Curvature

```cpp
void tankFromCurvature(float curvature, float vAvg, float vMax,
                       float leftOut[], float rightOut[]) {
    float vLeft  = vAvg * (1.0f + curvature * TRACK_WIDTH / 2.0f);
    float vRight = vAvg * (1.0f - curvature * TRACK_WIDTH / 2.0f);

    // Clamp to max speed
    vLeft  = fmaxf(-vMax, fminf(vMax, vLeft));
    vRight = fmaxf(-vMax, fminf(vMax, vRight));

    *leftOut  = vLeft;
    *rightOut = vRight;
}
```

---

## Slew Rate Limiting

Prevents sudden speed changes (reduces skidding):

```cpp
class Slew {
    float limit;
    float current;
public:
    Slew(float lim) : limit(lim), current(0) {}

    float next(float target) {
        float diff = target - current;
        if (diff > limit) diff = limit;
        if (diff < -limit) diff = -limit;
        current += diff;
        return current;
    }
};

Slew slewLeft(SLEW_MAX_CHANGE);
Slew slewRight(SLEW_MAX_CHANGE);
```

Usage:
```cpp
vLeft  = slewLeft.next(vLeftRaw);
vRight = slewRight.next(vRightRaw);
```

---

## Main Pure Pursuit Loop

```cpp
PursuitResult followPath(float x, float y, float theta,
                          const Waypoint path[], int pathLen,
                          float lookahead, float vMax) {

    // 1. Find lookahead point
    int idx = findLookaheadIndex(x, y, path, pathLen, lookahead);

    // 2. Skip behind segments (path pruning)
    idx = prunePath(path, pathLen, idx, x, y);

    // 3. Compute distance to lookahead
    float L = dist(x, y, path[idx].x, path[idx].y);
    if (L < 1.0f) L = 1.0f;  // avoid div by zero

    // 4. Signed curvature
    float curv = signedCurvature(x, y, theta, path[idx], L, TRACK_WIDTH);

    // 5. Speed (can be per-waypoint)
    float speed = path[idx].speed;

    return {curv, speed};
}
```

---

## Parameters

| Parameter | Value | Notes |
|-----------|-------|-------|
| LOOKAHEAD_DIST | 10–16 in | Larger = smoother, smaller = tighter |
| SLEW_MAX_CHANGE | 5–15 | Conservative: 5. Snappy: 15 |
| TRACK_WIDTH | 12.0 in | Center-to-center of left/right wheels |
| vMax | 30–50 in/s | Max drive speed |

---

## Signed Curvature vs Unsigned

| | Unsigned | Signed |
|---|----------|--------|
| Formula | `2*dy / L²` | `2*local_y / L²` |
| Direction | No | Yes |
| Use case | Car-like (can't spin in place) | Tank (can spin in place) |

Signed curvature is correct for tank steering where the robot can rotate in place.
