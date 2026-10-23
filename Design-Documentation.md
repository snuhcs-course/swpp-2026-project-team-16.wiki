# Design Documentation

## 1. Document Revision History

| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v0.1.0 | 2026-09-29 | Initial system architecture and API design for Iteration 1 | SoonYoung Park |
| v0.1.1 | 2026-10-06 | Updated the backend stack to Django, the routing module to the TMAP API, and the UI architecture | SoonYoung Park |
| v0.1.2 | 2026-10-07 | Added the complete JSON API specification | Anton |
| v0.1.3 | 2026-10-09 | Refined the screen flow and Gemini briefing specification; added findings from the Iteration 1 prototype | SoonYoung Park |
| v0.2.0 | 2026-10-21 | Iteration 2: added the local street graph, elevation analysis, route scoring, authentication and route APIs, algorithms, screen flow, and Iteration 2 findings | Yewon Lee |
| v0.2.1 | 2026-10-21 | Added a diagram showing the system architecture | Anton |
| v0.2.2 | 2026-10-23 | Added slope color rules (PR #19) and ground-truth findings for traffic signals and elevation (PR #22) | Yewon Lee |

---

## 2. System Design

### System Architecture

RunTime uses a client-server architecture. The backend handles route generation, map data processing, and AI-generated briefings.

```text
[ Android App ]  (Jetpack Compose, NAVER Map, Credential Manager for Google sign-in)
      │ (HTTP / REST API, token authentication)
      ▼
[ Django Backend ]
  ├── 1. Street Graph (local Seoul OSM walking graph; Overpass API fallback outside Seoul)
  ├── 2. Waypoint Sampler & Router (OSMnx / NetworkX shortest paths)
  ├── 3. Route Features (Open-Meteo elevation, OSM traffic signal nodes)
  ├── 4. Scoring (rank candidates and return up to 3 options)
  ├── 5. LLM Briefing (Google Gemini 3.1 Flash Lite API)
  ├── 6. Place Search (TMAP POI API)
  └── 7. Accounts (registration, log-in, Google sign-in, and log-out)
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
        Google["Google Sign-In"]
    end

    Android <-->|"REST API"| Django

    Django <--> OSM
    Django <--> Overpass
    Django <--> OpenMeteo
    Django <--> TMAP
    Django <--> Gemini
    Django <--> Google
```

The app also uses the Open-Elevation API to display route slopes and slope colors on the result screen.

#### Architectural Rationale

- **Client-server architecture:** The backend handles geometric sampling, OSM data processing, and LLM API calls. This keeps the app’s resource usage low.
- **REST API:** A request-response model fits the workflow: the user submits route parameters, and the server returns up to three route options.
- **Django backend:** Django was selected over lighter frameworks because its built-in ORM supports user and route data management, and its views provide a structured way to build the REST API.
- **TMAP POI integration:** TMAP provides place search suited to Korean locations. Routes are generated on the OpenStreetMap walking network rather than through the TMAP Pedestrian API. This lets the system control waypoint placement and measure traffic signals and elevation on the same network.
- **Local street graph:** During Iteration 2, the public Overpass API was often at capacity, causing route generation to fail in areas without cached data. The Seoul walking graph is now built from a BBBike OSM extract and stored on the server.

---

### Prototype Findings (Iteration 1)

#### 1. Features Tested and Results

- **OSM and TMAP routing:** Replaced mock routes with a walking route algorithm based on OSM data, combined with TMAP POI search.
- **Gemini briefing:** Integrated `gemini-3.1-flash-lite` to generate concise pre-run briefings in Korean and English, with template-based fallback messages.
- **Public map server latency:** Requests that fetch fresh OSM data can take a long time. A 35-second timeout returns an HTTP 503 response. Requests for cached data are much faster.

#### 2. Design Changes Based on Findings

- **Route options:** Expanded route generation from loops based on a start point and distance to include point-to-point routes, using an optional `end_point`.
- **Shortest-path fallback notice:** Added the `is_shortest_path` boolean field. The app uses it to notify users when the routing algorithm returns a shortest path instead of a route close to the requested distance, such as when the requested distance exceeds the available local network.
- **Network permission handling:** Added debug-specific `ACCESS_LOCAL_NETWORK` handling for Android 17 emulator and local server connectivity.

#### 3. Planned Features for the Next Iteration

- **Map integration:** Display interactive maps and route polylines in the Android app using the generated coordinates.
- **Route information:** Add elevation profiles and traffic signal and crosswalk counts to route summaries.

---

### Prototype Findings (Iteration 2)

#### 1. Features Tested and Results

- **Account management:** Added sign-up, log-in, and log-out screens with validation in both the app and server. Google sign-in uses Credential Manager and server-side ID token verification. The server can revoke tokens, and the app returns to the log-in screen when a session expires.
- **Elevation and traffic signals:** Added elevation analysis using Open-Elevation, including uphill sections and slope colors on the map. Traffic signals are counted from OSM nodes tagged `highway=traffic_signals`.
- **Route scoring and options:** Candidates are scored using elevation gain, traffic signal count, and distance error. The app displays up to three options, each with a briefing based on its route data.
- **Route naming:** Users can name and rename saved routes. Until a route is named, the app displays “start -> end [distance].”
- **Local street graph:** Route generation in Seoul now takes about 0.1–2 seconds to retrieve map data. A fresh Overpass request previously took 35–64 seconds or failed.

#### 2. Design Changes Based on Findings

- **Overpass dependency:** The public Overpass server returned “at capacity” errors, preventing end-to-end testing in new areas. We switched to a local Seoul graph built with `python manage.py build_street_graph`.
- **Optional route name:** Requiring a name when saving (PR #11) prevented routes from being saved in the app. The name is now optional, and unnamed routes use a default display title (PR #14).
- **Server-side elevation data:** The backend now measures elevation using Open-Meteo so that route scoring and briefings can use elevation data before returning a response. The app still uses Open-Elevation for slope details, so the reported values may differ slightly.
- **Ground-truth setup (PR #22):** Added eight fixed routes in Seoul and a command to compare system measurements with values checked by hand. Before collecting ground-truth values, the system measurements revealed two issues:
  - Traffic signals appear to be undercounted. Routes in central areas such as City Hall, Gangnam, and Hongdae return zero signals. The counter currently uses only nodes tagged `highway=traffic_signals` (4,927 in the Seoul extract). Signalized crossings use the `crossing=traffic_signals` tag (7,062), but that tag is dropped when the graph is built. In addition, multiple signal nodes at one intersection may be counted separately.
  - Flat routes, including Yeouido Park and Banpo Hangang Park, show 25–35 m of elevation gain, which may be caused by noise in the elevation data.
  - Traffic signal counting will be updated after ground-truth values are collected so that the effect of the change can be measured.

#### 3. Planned Features for the Next Iteration

- Run tracking (GPS, background recording, and run summaries) and run history.
- Turn-by-turn voice guidance and route reviews.
- LLM preference mapping to adjust route-scoring weights based on the user’s natural-language preferences.

---

## 3. Design Details

### API Specification (JSON Schema)

Responses use JSON. Most custom error responses follow this format:

```json
{
  "status": "error",
  "message": "Description of the error."
}
```

The response format varies by endpoint:

- Authentication endpoints return a status and data object.
- Route generation returns a status and data object.
- `GET /api/v1/routes/saved/` returns an array directly.
- Saved-route detail endpoints return a status and data object.

#### Register

`POST /api/v1/auth/register/` returns **201 Created** when registration succeeds:

```json
{
  "status": "success",
  "data": {
    "username": "runner1",
    "email": "runner@example.com",
    "token": "your-token"
  }
}
```

It returns **400 Bad Request** if a required field is missing or the username already exists.

#### Login

`POST /api/v1/auth/login/` returns **200 OK** when login succeeds:

```json
{
  "status": "success",
  "data": {
    "username": "runner1",
    "email": "runner@example.com",
    "token": "your-token"
  }
}
```

It returns **400 Bad Request** if the username or password is missing, and **401 Unauthorized** if the credentials are invalid.

#### Google Sign-In and Log-Out

`POST /api/v1/auth/google/` accepts `{"credential": "<Google ID token>"}`. If an account with that email exists, it returns the same data as the log-in endpoint. It returns **401** for an invalid token, **404** if no account uses the email (the app then opens the sign-up screen), and **409** if multiple accounts use the email.

`POST /api/v1/auth/logout/` requires authentication, deletes the user’s token, and returns **200 OK**.

#### Generate a Route

`POST /api/v1/routes/generate/` returns **200 OK**:

```json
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
```

`options` contains up to three routes, ordered from lowest score to highest. The top-level route fields match those of `options[0]`. The returned `distance` is the generated route distance in meters. `elevation_gain_m` is `null` if the elevation lookup fails.

Invalid input returns **400 Bad Request**. If map data cannot be retrieved within 35 seconds, the endpoint returns **503 Service Unavailable**.

#### Saved Routes

`GET /api/v1/routes/saved/` returns **200 OK** with an array of saved routes. If the user has no saved routes, it returns an empty array:

```json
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
```

`POST /api/v1/routes/saved/` accepts either a `route_id` or a `temporary_route_id`, and an optional `name`. If no name is provided, it is saved as an empty string. `PATCH /api/v1/routes/saved/{route_id}/` with `{"name": "..."}` renames a saved route.

- Saving a temporary route returns **201 Created** and includes the new saved route’s `route_id`.
- Saving an existing route returns **201 Created** with a success message.
- Providing neither ID returns **400 Bad Request**.
- An unknown route or temporary route returns **404 Not Found**.

`GET /api/v1/routes/saved/{route_id}/` returns **200 OK** with the saved route inside `data`. `DELETE` on the same URL removes the route from the current user’s saved routes and returns **200 OK**. Both endpoints return **404 Not Found** if the route is not saved by the current user.

#### Authentication Token Specification

The registration and login endpoints are public. Route generation accepts requests with or without authentication. The profile and saved-route endpoints require authentication.

For authenticated requests, include the token in the HTTP header:

```text
Authorization: Token your-token
```

Authentication is optional for route generation. If the request is authenticated, the temporary route is associated with that user.

#### GeoJSON Schema

Coordinates use **longitude first, latitude second**, in decimal degrees.

##### GeoJSON Point

A starting or ending point is represented as a GeoJSON Point:

```json
{
  "type": "Point",
  "coordinates": [126.9784, 37.5665]
}
```

##### GeoJSON LineString

A route is represented as a GeoJSON LineString:

```json
{
  "type": "LineString",
  "coordinates": [
    [126.9784, 37.5665],
    [126.9791, 37.5672]
  ]
}
```

#### RunningRoute

The Python `RunningRoute` dataclass contains the following fields:

| Field | Type | Description |
|---|---|---|
| distance | Integer | Route distance in meters; must be greater than zero. |
| briefing | String | Description or briefing for the generated route; cannot be empty. |
| route | List of GeoJSONLineString | One or more route lines. |
| is_shortest_path | Boolean | `true` when the end point cannot be reached within the requested distance and the shortest path is returned. |
| traffic_light_count | Integer | Number of traffic signal nodes the route passes. |
| elevation_gain_m | Integer or null | Total elevation gain; `null` if the lookup fails. |
| score | Float or null | Route ranking score; lower scores are better. |

#### Endpoint Reference

| Endpoint | Method | Request | Response | Authentication |
|---|---|---|---|---|
| `/api/v1/auth/register/` | POST | JSON: `username`, `email`, `password` | **201** with user details and token; **400** for missing fields, invalid email, password under 8 characters, or an existing username/email | No |
| `/api/v1/auth/login/` | POST | JSON: `username`, `password` | **200** with user details and token; **400** for missing fields; **401** for invalid credentials | No |
| `/api/v1/auth/google/` | POST | JSON: `credential` (Google ID token) | **200** with user details and token; **401** for an invalid token; **404** if no account exists; **409** if multiple accounts use the email | No |
| `/api/v1/auth/logout/` | POST | No body | **200**; deletes the user’s token | Yes |
| `/api/v1/users/my_profile/` | GET | No body | **200** with the current user’s username and email; **401** if unauthenticated | Yes |
| `/api/v1/routes/generate/` | POST | JSON: `starting_point` (GeoJSON Point), optional `end_point` (GeoJSON Point), `distance` (integer, meters), `language` (`ko` or `en`), and optional `starting_point_name` / `end_point_name` | **200** with the best route and up to three `options`; **400** for invalid input; **503** if the map server times out | Optional |
| `/api/v1/places/search/` | GET | Query parameters: `keyword`, `language` | **200** with the top five TMAP POI search results | No |
| `/api/v1/routes/saved/` | GET | No body | **200** with an array of saved routes | Yes |
| `/api/v1/routes/saved/` | POST | JSON with `route_id` or `temporary_route_id`, and optional `name` | **201** with a success message and new `route_id`; **400** if neither ID is provided; **404** if the route is not found | Yes |
| `/api/v1/routes/saved/{route_id}/` | GET | Route ID in URL; no body | **200** with the saved route in `data`; **404** if it is not saved by the current user | Yes |
| `/api/v1/routes/saved/{route_id}/` | PATCH | JSON: `name` | **200** with the updated name; **400** if the name is blank | Yes |
| `/api/v1/routes/saved/{route_id}/` | DELETE | Route ID in URL; no body | **200** with a deletion message; **404** if the route is not saved by the current user | Yes |

#### Generate-Route Request Example

```http
POST /api/v1/routes/generate/
Content-Type: application/json
Authorization: Token your-token
```

```json
{
  "starting_point": {
    "type": "Point",
    "coordinates": [126.9784, 37.5665]
  },
  "end_point": null,
  "distance": 2500,
  "language": "en"
}
```

---

### Key Algorithms & Component Design

#### 1. Geometric Waypoint Sampling

- **Loop routes:** Sample four waypoints on a circle around the start point and test four rotations.
- **Point-to-point routes:** Sample a waypoint on an ellipse with the start and end points as its foci, testing six positions.
- **Out-and-back routes:** Select a turnaround point in each of eight directions.
- For each candidate, connect the waypoints using shortest paths on the street network. Adjust the candidate’s size by the ratio of the target distance to the actual distance, repeating up to four times until the route is within ±5% of the target.

#### 2. Street Graph

- `python manage.py build_street_graph` downloads a Seoul OSM extract from BBBike, applies the OSMnx walking filter, preserves traffic signal nodes during graph simplification, and saves the graph. The graph contains approximately 360,000 nodes.
- For each request, the system extracts the area around the start point from this graph. Outside Seoul, or if the local graph file is unavailable, it retrieves the graph from Overpass.

#### 3. Route Features and Scoring

- **Elevation:** The system samples each candidate route every 50 m, up to 200 points, and looks up elevation using Open-Meteo. It calculates total elevation gain and up to three main uphill sections, including each section’s start point in kilometers, length, and elevation gain.
- **Traffic signals:** The system counts nodes tagged `highway=traffic_signals` along the route. A node is counted again if the route passes it more than once.
- **Score:** `1.0 × elevation gain (m) + 10 × traffic signals + 5 × distance error (%)`. Lower scores are better. The system scores candidates within 15% of the target distance and returns the top three. The weights are currently fixed; LLM-based weight adjustment is planned for Iteration 3.

#### 4. LLM Briefing Pipeline

- Uses `gemini-3.1-flash-lite` to generate a two- or three-sentence pre-run briefing in Korean or English. The briefing uses measured distance, elevation gain, traffic signals, and uphill sections. Briefings for the three route options are generated in parallel.
- If the LLM API is unavailable, the system uses structured fallback templates. Elevation details are omitted when elevation data is unavailable.

#### 5. Slope Colors (App, PR #19)

- The app retrieves elevation data along the route using Open-Elevation, divides the route into segments, and calculates each segment’s slope using the actual distance between points.
- Each segment is colored according to its slope:
  - **5% or more:** Red (steep uphill)
  - **2.5% to less than 5%:** Yellow (moderate uphill)
  - **-2.5% to less than 2.5%:** Green (nearly flat)
  - **Below -2.5%:** Blue (downhill)
- If elevation data is unavailable, the route is shown in its default color.

---

### Client UI Architecture (Android)

![Screen Flow](https://plain-apac-prod-public.komododecks.com/202610/21/2J0S61pyAFuPUVvxCQkW/image.png)

#### Screen Flow

```text
                  [ SplashScreen ]
                         │ (Auto transition)
                         ▼
┌──────────────────► [ LoginScreen ] ◄────────► [ SignUpScreen ]
│                        │  (Log-in / Google sign-in / Sign-up)
│                        ▼
│              [ RouteInputScreen ]
│                        │ (On Generate click)
│                        ▼
│               [ GeneratingScreen ]
│                        │ (On API success)
│                        ▼
│              [ RouteResultScreen ]
│          (3 option boxes, slope-colored map)
│                        │
│                        ▼
└─── (Log-out / ──── [ MyPageScreen ]
    session expired)  (Saved routes / Rename / Swipe-to-Delete)
```

---

## 4. Design Patterns

*(To be documented in detail during Iteration 5.)*