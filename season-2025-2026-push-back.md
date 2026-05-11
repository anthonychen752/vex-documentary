# Season 2025-2026: Push Back

> **Game:** VEX AI Competition — Push Back
> **Season:** 2025-2026

---

## Game Overview

Push Back is a VEX AI competition where two robots per alliance (one **Manager**, one **Worker**) collaborate autonomously to collect balls and score in mobile goals. No driver control during competition — everything is autonomous.

## Field Layout

- **Field size:** 3690 × 3690 mm (369 × 369 cm)
- **Origin:** Center of field (0, 0)
- **Coordinate system:** VEX GPS coords — X-East, Y-North, 0° = North
- **Corner goals:** Waypoints at **−70, 120 | 70, 120 | −70, −120 | 70, −120** (cm)

## Scoring Phases

### 1. Isolation Phase (0:00–)
Each robot works independently — collecting balls from their side of the field.

### 2. Interaction Phase
Robots work together — depositing balls into the mobile goal to score points.

## Objects

| Object | Description |
|--------|-------------|
| Red Ball | Collectible, red team |
| Blue Ball | Collectible, blue team |
| Mobile Goal | Scoring target, can be moved |
| Heuristic Zone | Detection zone (no physical object) |

## Robot Roles

| Role | Description |
|------|-------------|
| **Manager** | Primary collector, scores balls |
| **Worker** | Secondary collector, supports scoring |

## Field Planning Tool

Use **[path.jerryio.com](https://path.jerryio.com)** to plan waypoint paths:
- **Format:** cm units, VEX GPS coords (X-East, Y-North)
- **Origin:** Field center (−184.5 to +184.5 cm)
- **Export:** Waypoint list per line: `x,y,speed{,heading}`

---

## Key Waypoints (3177B)

| Purpose | Coordinates (cm) |
|---------|-------------------|
| Corner goal NW | −70, 120 |
| Corner goal NE | 70, 120 |
| Corner goal SW | −70, −120 |
| Corner goal SE | 70, −120 |

> Ball collection sweep waypoints: TBD from path.jerryio.com export
