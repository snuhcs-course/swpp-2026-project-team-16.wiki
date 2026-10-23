# Design Documentation

## 1. Document Revision History
| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v0.1.0 | 2026-09-29 | Initial system architecture & API design for Iter1 | SoonYoung Park |
| v0.1.1 | 2026-10-06 | Updated backend stack (Django), routing module (TMAP API), UI architecture | SoonYoung Park |
| v0.1.2 | 2026-10-07 | Added full current JSON API | Anton |
| v0.1.3 | 2026-10-09 | Refined screen flow/LLM spec (Gemini), added Iteration 1 Prototype Findings | SoonYoung Park |
| v0.2.0 | 2026-10-21 | Iteration 2: architecture (local street graph, elevation, scoring), auth & route APIs, algorithms, screen flow, Iteration 2 findings | Yewon Lee |
| v0.2.1 | 2026-10-21 | Added diagram for architectural state | Anton |
| v0.2.2 | 2026-10-23 | Slope color rules (PR #19), ground truth findings on traffic signals and elevation (PR #22) | Yewon Lee |

---

## 2. System Design

### System Architecture
The RunTime platform follows a Client-Server architecture separating path generation, data parsing, and AI evaluation.

```text
[ Android App ]  (Jetpack Compose, NAVER Map, Credential Manager for Google sign-in)
      │ (HTTP / REST API, Token auth)
      ▼
[ Django Backend ]
  ├── 1. Street Graph (local Seoul OSM walking graph; Overpass API fallback outside Seoul)
  ├── 2. Waypoint Sampler & Router (OSMnx / NetworkX shortest paths)
  ├── 3. Route Features (Open-Meteo elevation, OSM traffic signal nodes)
  ├── 4. Scoring (rank candidates, return top 3 options)
  ├── 5. LLM Briefing (Google Gemini 3.1 Flash Lite API)
  ├── 6. Place Search (TMAP POI API)
  └── 7. Accounts (register / log-in / Google log-in / log-out)
```
```mermaid
flowchart LR
    subgraph Frontend["Frontend"]
        Android["Android App"]
    end

    subgraph Backend["Backend"]
        Django["Django REST API"]
        SQLite[("SQLite Database")]
        Django <--> SQLite
    end

    subgraph ThirdParty["Third-Party APIs"]
        OSM["OpenStreetMap"]
        Overpass["Overpass API"]
        OpenMeteo["Open-Meteo"]
        TMAP["TMAP POI API"]
        Gemini["Google Gemini API"]
        Google["Google Sign-in"]
    end

    Android <-->|"REST API"| Django

    Django <--> OSM
    Django <--> Overpass
    Django <--> OpenMeteo
    Django <--> TMAP
    Django <--> Gemini
    Django <--> Google
```
The app also calls the Open-Elevation API to show slope details and slope colors on the result screen.


#### Architectural Rationale
- Client-Server Model: Offloads heavy geometric sampling, OSM data parsing, and LLM API calls from the mobile device to the server, ensuring low mobile resource usage.
- REST API over WebSocket: Request-response style fits the workflow well (user submits parameters once, server computes and returns 2-3 route candidates).
- Django Backend Framework: Selected over lightweight frameworks to utilize built-in ORM for User/Route data management and structured REST API views.
- TMAP POI Integration: Chosen for native Korean place searching. Walking routes are generated on the OpenStreetMap walking network instead of the TMAP Pedestrian API, so that we can control waypoints, count traffic signals, and measure elevation on the same graph.
- Local Street Graph: The public Overpass API was at capacity during Iteration 2 and route generation failed for uncached areas. The Seoul walking graph is now built once from a BBBike OSM extract and stored on the server.

---

### Prototype Findings (Iteration 1)

#### 1. Attempted Features & Results
- OSM & TMAP Hybrid Routing: Successfully replaced mock routes with an OSM-based walking route algorithm combined with TMAP POI search.
- Gemini Briefing Integration: Integrated gemini-3.1-flash-lite to generate concise bilingual pre-run briefings (with template fallback logic).
- Public Map Server Latency: Identified that cold requests fetching fresh OSM map data can take time (~35s timeout limit handled with HTTP 503 response), whereas subsequent cached requests execute rapidly.

#### 2. Design Changes Based on Learnings
- Route Options Expansion: Evolved from simple loop generation (Start + Distance) to supporting flexible A-to-B point-to-point routes by introducing an optional end_point.
- Shortest Path Fallback Notice: Added an is_shortest_path boolean flag to notify users on the frontend whenever the routing algorithm falls back to the shortest path case (e.g., when requested distance exceeds available local network boundaries).
- Network Permission Handling: Added debug-specific ACCESS_LOCAL_NETWORK handling for Android 17 emulator/local server connectivity.

#### 3. Planned Features for Next Iteration
- Map Connection (UI Integration): Render interactive map views with polylines on the Android UI (connecting generated coordinate lists).
- Enhanced Obstacle Parsing: Wire up elevation profiles and crosswalk/traffic signal counters into user-facing route summaries.

---

### Prototype Findings (Iteration 2)

#### 1. Attempted Features & Results
- Account Management: Sign-up / log-in / log-out screens with validation on both app and server, Google sign-in (Credential Manager + server-side ID token check), server-side token revocation, and returning to log-in when the session expires.
- Elevation & Signals: Elevation analysis in the app (Open-Elevation, slope sections and slope colors on the map) and traffic signal counting from OSM `highway=traffic_signals` nodes.
- Scoring & Options: Candidates are scored with elevation gain, traffic signals, and distance error; the top 3 are shown as option boxes, each with its own data-based briefing.
- Route Naming: Saved routes can be named and renamed; the app shows "start -> end [distance]" until renamed.
- Local Street Graph: Route generation in Seoul now takes about 0.1-2s for map data (previously a fresh Overpass request could take 35-64s or fail).

#### 2. Design Changes Based on Learnings
- Overpass Dependency: The public Overpass server returned "at capacity" errors, blocking end-to-end testing for new areas. We moved to a local Seoul graph built with `python manage.py build_street_graph`.
- Route Name Optional: Requiring a name when saving (PR #11) broke saving from the app; the name became optional with a default display title (PR #14).
- Elevation on the Server: Scoring and briefings need elevation before the response is sent, so the backend now measures elevation itself (Open-Meteo). The app still uses Open-Elevation for slope details, so the numbers can differ slightly.
- Ground Truth Setup (PR #22): 8 fixed routes in Seoul with a command that compares system values with values checked by hand. Before any truth was collected, the system values already showed two problems:
  - Traffic signals look undercounted. Downtown routes (City Hall, Gangnam, Hongdae) get 0. The counter only uses nodes tagged `highway=traffic_signals` (4,927 in the Seoul extract), but signalized crosswalks are tagged `crossing=traffic_signals` (7,062), and that tag is dropped when the graph is built. Several signal nodes at one intersection can also be counted separately.
  - Flat routes (Yeouido Park, Banpo Hangang Park) get 25-35m of climbing, which is likely noise from the elevation data.
  - We will fix the signal counting after the ground truth values are collected, so the change can be measured.

#### 3. Planned Features for Next Iteration
- Run tracking (GPS, background recording, run summary) and run history.
- Turn-by-turn voice guidance and route reviews.
- LLM preference mapping: adjust scoring weights from the user's natural-language preferences.

---

## 3. Design Details

### API Specification (JSON Schema)

Responses use JSON. Most custom error responses have this format:

{
  "status": "error",
  "message": "Description of the error."
}

Success responses vary by endpoint:
- Authentication endpoints return status and data.
- Route generation returns status and data.
- GET /api/v1/routes/saved/ returns an array directly.
- Saved-route detail endpoints return status and data.

##### Register
POST /api/v1/auth/register/ returns **201 Created** when registration succeeds:

{
  "status": "success",
  "data": {
    "username": "runner1",
    "email": "runner@example.com",
    "token": "your-token"
  }
}

It returns **400 Bad Request** if a required field is missing or the username already exists.

##### Login
POST /api/v1/auth/login/ returns **200 OK** when login succeeds:

{
  "status": "success",
  "data": {
    "username": "runner1",
    "email": "runner@example.com",
    "token": "your-token"
  }
}

It returns **400 Bad Request** if username or password is missing, and **401 Unauthorized** if the credentials are invalid.

##### Google Log-in / Log-out
POST /api/v1/auth/google/ takes `{"credential": "<Google ID token>"}` and returns the same data as log-in for an existing user with that email. It returns **401** for an invalid token, **404** if no account uses the email (the app then opens sign-up), and **409** if several accounts use the email.

POST /api/v1/auth/logout/ (authenticated) deletes the user's token and returns **200 OK**.

##### Generate a Route
POST /api/v1/routes/generate/ returns **200 OK**:

{
  "status": "success",
  "data": {
    "temporary_route_id": 123,
    "route": {
      "distance": 2500,
      "briefing": "This 2.5km route has 25m of climbing and 2 traffic lights.",
      "route": [
        {
          "type": "LineString",
          "coordinates": [
            [126.9784, 37.5665],
            [126.9791, 37.5672]
          ]
        }
      ],
      "is_shortest_path": false,
      "traffic_light_count": 2,
      "elevation_gain_m": 25,
      "score": 45.0
    },
    "options": [
      {"temporary_route_id": 123, "route": {"...": "same as route above"}},
      {"temporary_route_id": 124, "route": {"...": "second option"}},
      {"temporary_route_id": 125, "route": {"...": "third option"}}
    ]
  }
}

`options` has up to 3 routes, best (lowest score) first; the top-level fields are the same as `options[0]`. The returned distance is the generated route distance in meters. `elevation_gain_m` is `null` if the elevation lookup fails. Invalid input returns **400 Bad Request**. Map data timeouts (>35s) return **503 Service Unavailable**.

##### Saved Routes
GET /api/v1/routes/saved/ returns **200 OK** with an array of saved routes. If the user has no saved routes, it returns an empty array:

[
  {
    "id": 45,
    "distance": 2500,
    "briefing": "Generated a running loop.",
    "route": [
      {
        "type": "LineString",
        "coordinates": [
          [126.9784, 37.5665],
          [126.9791, 37.5672]
        ]
      }
    ],
    "name": "",
    "start_name": "COEX",
    "end_name": "",
    "created_by": "runner1",
    "saved_at": "2026-10-07T02:00:00Z"
  }
]

POST /api/v1/routes/saved/ accepts either a route_id or a temporary_route_id, and an optional `name` (empty if missing). PATCH /api/v1/routes/saved/{route_id}/ with `{"name": "..."}` renames a saved route.
- Saving a temporary route returns **201 Created**, including the new saved route’s route_id.
- Saving an existing route returns **201 Created** with a success message.
- Providing neither ID returns **400 Bad Request**.
- An unknown route or temporary route returns **404 Not Found**.

GET /api/v1/routes/saved/{route_id}/ returns **200 OK** with the saved route inside data. DELETE on the same URL removes the route from the user’s saved routes and returns **200 OK**. Both return **404 Not Found** if the route is not saved by the current user.

#### Authentication Token Specification
The registration and login endpoints are public. Route generation allows requests with or without authentication. The profile and saved-route endpoints require authentication.

For authenticated requests, send the token in the HTTP header:

Authorization: Token your-token

Route generation is optional-authentication. If the request is authenticated, the temporary route is associated with that user.

#### GeoJSON Schema
Coordinates use **longitude first, latitude second**, in decimal degrees.

##### GeoJSON Point
A starting or ending point is a GeoJSON Point:

{
  "type": "Point",
  "coordinates": [126.9784, 37.5665]
}

##### GeoJSON LineString
A route line is a GeoJSON LineString:

{
  "type": "LineString",
  "coordinates": [
    [126.9784, 37.5665],
    [126.9791, 37.5672]
  ]
}

#### RunningRoute
The Python RunningRoute dataclass contains:

| Field | Type | Description |
|---|---|---|
| distance | Integer | Route distance in meters; must be greater than zero. |
| briefing | String | Description/briefing of the generated route; cannot be empty. |
| route | List of GeoJSONLineString | One or more route lines. |
| is_shortest_path | Boolean | True when the end point can't be reached within the distance and the shortest path is returned. |
| traffic_light_count | Integer | Traffic signal nodes the route passes. |
| elevation_gain_m | Integer or null | Total elevation gain; null if the lookup failed. |
| score | Float or null | Ranking score (lower is better). |

#### Endpoint Reference

| Endpoint | Method | Request | Response | Authentication |
|---|---|---|---|---|
| /api/v1/auth/register/ | POST | JSON: username, email, password | **201** with user details and token; **400** for missing fields, invalid email, password under 8 characters, or existing username/email | No |
| /api/v1/auth/login/ | POST | JSON: username, password | **200** with user details and token; **400** for missing fields; **401** for invalid credentials | No |
| /api/v1/auth/google/ | POST | JSON: credential (Google ID token) | **200** with user details and token; **401** invalid token; **404** no account; **409** multiple accounts | No |
| /api/v1/auth/logout/ | POST | No body | **200**; deletes the user's token | Yes |
| /api/v1/users/my_profile/ | GET | No body | **200** with current user's username and email; **401** if unauthenticated | Yes |
| /api/v1/routes/generate/ | POST | JSON: starting_point (GeoJSON Point), end_point (optional GeoJSON Point), distance (int, meters), language (ko/en), starting_point_name / end_point_name (optional) | **200** with the best route and up to 3 `options`; **400** for invalid input; **503** for map server timeout | Optional |
| /api/v1/places/search/ | GET | Query param: keyword, language | **200** with top 5 TMAP POI search results | No |
| /api/v1/routes/saved/ | GET | No body | **200** with an array of saved routes | Yes |
| /api/v1/routes/saved/ | POST | JSON with route_id or temporary_route_id, optional name | **201** with success message & new route_id; **400** if no ID provided; **404** if route not found | Yes |
| /api/v1/routes/saved/{route_id}/ | GET | Route ID in URL; no body | **200** with saved route in data; **404** if not saved by current user | Yes |
| /api/v1/routes/saved/{route_id}/ | PATCH | JSON: name | **200** with the new name; **400** for a blank name | Yes |
| /api/v1/routes/saved/{route_id}/ | DELETE | Route ID in URL; no body | **200** with deletion message; **404** if not saved by current user | Yes |

#### Generate-route request example

POST /api/v1/routes/generate/
Content-Type: application/json
Authorization: Token your-token

{
  "starting_point": {
    "type": "Point",
    "coordinates": [126.9784, 37.5665]
  },
  "end_point": null,
  "distance": 2500,
  "language": "en"
}

---

### Key Algorithms & Component Design

#### 1. Geometric Waypoint Sampling
- Loop: 4 waypoints on a circle around the start, tried at 4 rotations. Point-to-point: a waypoint on an ellipse with the start and end as foci, tried at 6 positions. Out-and-back: a turnaround point in 8 directions.
- Each candidate connects its waypoints with shortest street paths and rescales its size by target / actual distance until it is within ±5% (up to 4 tries).

#### 2. Street Graph
- `python manage.py build_street_graph` downloads the Seoul OSM extract (BBBike), applies the same walking filter OSMnx uses, keeps traffic signal nodes through simplification, and saves the graph (about 360k nodes).
- For each request, the area around the start is cut out of this graph; outside Seoul (or without the file) the graph is downloaded from Overpass.

#### 3. Route Features & Scoring
- Elevation: each candidate is sampled every 50m (up to 200 points) and looked up with Open-Meteo; total gain and up to 3 main uphill sections (start km, length, gain) are computed.
- Signals: nodes tagged `highway=traffic_signals` on the route are counted (a node passed twice counts twice).
- Score = 1.0 × elevation gain (m) + 10 × traffic signals + 5 × distance error (%); lower is better. Candidates within 15% of the target distance are scored and the top 3 are returned. Weights are constants for now (LLM-adjusted in Iteration 3).

#### 4. LLM Briefing Pipeline
- Uses gemini-3.1-flash-lite to generate 2-3 sentence pre-run briefings in English or Korean from the measured distance, elevation gain, traffic signals, and uphill sections; the 3 options' briefings are generated in parallel.
- Employs structured fallback templates if the LLM API is unreachable; elevation is left out when it is unknown.

#### 5. Slope Colors (App, PR #19)
- The app fetches elevation along the route (Open-Elevation), splits the route into segments, and calculates the slope of each segment from the real distance between points.
- Each segment is drawn in a color by its slope: 5% or more = red (steep uphill), 2.5% to 5% = yellow (moderate uphill), -2.5% to 2.5% = green (nearly flat), below -2.5% = blue (downhill).
- If elevation is not available, the route keeps its normal color.

---

### Client UI Architecture (Android)
![Screen Flow](https://plain-apac-prod-public.komododecks.com/202610/21/2J0S61pyAFuPUVvxCQkW/image.png)
#### Screen Flow
```text
                  [ SplashScreen ]
                         │ (Auto Transition)
                         ▼
┌──────────────────► [ LoginScreen ] ◄────────► [ SignUpScreen ]
│                        │  (Log-in / Google sign-in / Sign-up)
│                        ▼
│              [ RouteInputScreen ]
│                        │ (On Generate Click)
│                        ▼
│               [ GeneratingScreen ]
│                        │ (On API Success)
│                        ▼
│              [ RouteResultScreen ]
│          (3 option boxes, slope-colored map)
│                        │
│                        ▼
└─── (Logout / ──── [ MyPageScreen ]
    session expired)  (Saved Routes / Rename / Swipe-to-Delete)
```
---

## 4. Design Patterns
*(Will be documented in detail during Iteration 5)*