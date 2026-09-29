# Design Documentation

## 1. Document Revision History
| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v1.0 | 2026-09-29 | Initial system architecture & API design for Iter1 | SoonYoung Park |

---

## 2. System Design

### System Architecture
The RunTime platform follows a Client-Server architecture separating path generation, data parsing, and AI evaluation.

```text
[ Android App ] 
      │ (HTTP / REST API)
      ▼
[ FastAPI Backend ]
  ├── 1. Waypoint Sampler Engine (geopy)
  ├── 2. Pedestrian Routing Module (Kakao/TMap API)
  ├── 3. Obstacle Parser (Open-Elevation API + OpenStreetMap Regex)
  └── 4. LLM Evaluation Engine (OpenAI / Gemini API)
```

#### Architectural Rationale
* **Client-Server Model:** Offloads heavy geometric sampling, OSM data parsing, and LLM API calls from the mobile device to the server, ensuring low mobile resource usage.
* **REST API over WebSocket:** Request-response style fits the workflow well (user submits parameters once, server computes and returns 2-3 route candidates).

---

## 3. Design Details

### API Specification (JSON Schema)

#### Request: `POST /api/v1/routes/generate`
```json
{
  "start_lat": 37.459,
  "start_lng": 126.952,
  "target_distance_km": 5.0,
  "user_preference": "flat and uninterrupted"
}
```

#### Response
```json
{
  "status": "success",
  "routes": [
    {
      "route_id": "route_01",
      "total_distance_m": 5120,
      "elevation_gain_m": 45,
      "signal_count": 3,
      "coordinates": [
        [126.952, 37.459],
        [126.953, 37.460]
      ],
      "llm_briefing": "A flat route with minimal traffic signals (3 total). Note the mild incline at 2km.",
      "pace_strategy": "Maintain 5'00" pace on flat areas, adjust to 5'20" near the 2km mark."
    }
  ]
}
```


### Key Algorithms & Component Design

#### 1. Geometric Waypoint Sampling
+ Calculates radius $R = D / (2\pi)$ based on target distance $D$.
+ Samples 2–3 waypoints using bearing angle sets (e.g., $90^\circ, 180^\circ, 270^\circ$).
+ Applies feedback scaling loops if returned API path length exceeds ±10% error margin.

#### 2. Obstacle Parsing Pipeline
+ Elevation: Queries Open-Elevation API for coordinate lists with local SRTM fallback/caching.
+ Signals: Parses guidance text regex and cross-references OSM crossing=traffic_signals nodes.

## 4. Design Patterns
(will be documented in detail during iteration 5)