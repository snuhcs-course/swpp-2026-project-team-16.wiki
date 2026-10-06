# Design Documentation

## 1. Document Revision History
| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v0.1.0 | 2026-09-29 | Initial system architecture & API design for Iter1 | SoonYoung Park |
| v0.1.1 | 2026-10-06 | Updated backend stack (Django), routing module (TMAP API), UI architecture | SoonYoung Park |
| v0.1.2 | 2026-10-07 | Added full current JSON API | Anton |

---

## 2. System Design

### System Architecture
The RunTime platform follows a Client-Server architecture separating path generation, data parsing, and AI evaluation.

```text
[ Android App ] 
      │ (HTTP / REST API)
      ▼
[ Django Backend ]
  ├── 1. Waypoint Sampler Engine
  ├── 2. Routing Module (TMAP Pedestrian API)
  ├── 3. Obstacle Parser (Open-Elevation API + OpenStreetMap Regex)
  └── 4. LLM Evaluation Engine (OpenAI / Gemini API)
```

#### Architectural Rationale
* **Client-Server Model:** Offloads heavy geometric sampling, OSM data parsing, and LLM API calls from the mobile device to the server, ensuring low mobile resource usage.
* **REST API over WebSocket:** Request-response style fits the workflow well (user submits parameters once, server computes and returns 2-3 route candidates).

* **Client-Server Model:** Offloads geometric sampling, OSM parsing, and LLM API processing from the mobile device, maintaining low client resource usage.

* **Django Backend Framework:** Selected over lightweight frameworks to utilize built-in ORM for User/Route data management and structured REST API views.

* **TMAP Pedestrian API Integration:** Chosen for superior pedestrian pathing (sidewalks, footpaths, crosswalks) and native waypoint (passList) support.

---

## 3. Design Details

### API Specification (JSON Schema)

Responses use JSON. Most custom error responses have this format:

```json
{
  "status": "error",
  "message": "Description of the error."
}
```

Success responses vary by endpoint:

- Authentication endpoints return `status` and `data`.
- Route generation returns `status` and `data`.
- `GET /api/v1/routes/saved/` returns an array directly.
- Saved-route detail endpoints return `status` and `data`.

##### Register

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

##### Login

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

It returns **400 Bad Request** if `username` or `password` is missing, and **401 Unauthorized** if the credentials are invalid.

##### Generate a route

`POST /api/v1/routes/generate/` returns **200 OK**:

```json
{
  "status": "success",
  "data": {
    "temporary_route_id": 123,
    "route": {
      "distance": 2500,
      "briefing": "Generated a loop using four nearby street points.",
      "route": [
        {
          "type": "LineString",
          "coordinates": [
            [126.9784, 37.5665],
            [126.9791, 37.5672]
          ]
        }
      ]
    }
  }
}
```

The returned `distance` is the generated route distance in meters. It may differ from the requested distance.

Invalid input returns **400 Bad Request**. Unexpected errors raised by the route algorithm are not caught by this view and may result in a server error.

##### Saved routes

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
    "created_by": "runner1",
    "saved_at": "2026-10-07T02:00:00Z"
  }
]
```

`POST /api/v1/routes/saved/` accepts either a `route_id` or a `temporary_route_id`.

- Saving a temporary route returns **201 Created**, including the new saved route’s `route_id`.
- Saving an existing route returns **201 Created** with a success message.
- Providing neither ID returns **400 Bad Request**.
- An unknown route or temporary route returns **404 Not Found**.

`GET /api/v1/routes/saved/{route_id}/` returns **200 OK** with the saved route inside `data`. `DELETE` on the same URL removes the route from the user’s saved routes and returns **200 OK**. Both return **404 Not Found** if the route is not saved by the current user.

#### Authentication Token Specification

The registration and login endpoints are public. Route generation allows requests with or without authentication. The profile and saved-route endpoints require authentication.

For authenticated requests, send the token in the HTTP header:

```http
Authorization: Token your-token
```

For example:

```http
GET /api/v1/users/my_profile/
Authorization: Token 0123456789abcdef...
```

This header format requires Django REST Framework’s `TokenAuthentication` to be enabled in the project settings. The views check `request.user.is_authenticated`; the authentication class that populates `request.user` is configured separately.

Route generation is optional-authentication. If the request is authenticated, the temporary route is associated with that user. Otherwise, it is created without a user. The saved-route endpoint only looks up temporary routes owned by the authenticated user, so an anonymous user’s generated temporary route cannot be saved through that endpoint as currently written.

#### GeoJSON Schema

Coordinates use **longitude first, latitude second**, in decimal degrees. JSON represents coordinate tuples as arrays.

##### GeoJSON Point

A starting point is a GeoJSON `Point`:

```json
{
  "type": "Point",
  "coordinates": [126.9784, 37.5665]
}
```

- `type` must be `"Point"`.
- `coordinates` must contain exactly two numbers: `[longitude, latitude]`.
- Longitude must be between `-180` and `180`.
- Latitude must be between `-90` and `90`.

##### GeoJSON LineString

A route line is a GeoJSON `LineString`:

```json
{
  "type": "LineString",
  "coordinates": [
    [126.9784, 37.5665],
    [126.9791, 37.5672]
  ]
}
```

- `type` is `"LineString"`.
- `coordinates` is an array of coordinate pairs.
- It must contain at least two points.
- Each point is `[longitude, latitude]`.

#### RunningRoute

The Python `RunningRoute` dataclass contains:

| Field | Type | Description |
|---|---|---|
| `distance` | Integer | Route distance in meters; must be greater than zero. |
| `briefing` | String | Description of the generated route; cannot be empty. |
| `route` | List of `GeoJSONLineString` | One or more route lines. |

Its `to_dict()` method serializes the route as an array of GeoJSON `LineString` objects:

```json
{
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
  ]
}
```

#### Endpoint Reference

| Endpoint | Method | Request | Response | Authentication |
|---|---|---|---|---|
| `/api/v1/auth/register/` | `POST` | JSON: `username`, `email`, `password` | **201** with user details and token; **400** for missing fields or an existing username | No |
| `/api/v1/auth/login/` | `POST` | JSON: `username`, `password` | **200** with user details and token; **400** for missing fields; **401** for invalid credentials | No |
| `/api/v1/users/my_profile/` | `GET` | No body | **200** with the current user’s `username` and `email`; **401** if unauthenticated | Yes |
| `/api/v1/routes/generate/` | `POST` | JSON: `starting_point` (GeoJSON Point), `distance` (integer greater than 100, in meters) | **200** with a temporary route ID and route data; **400** for invalid input | Optional |
| `/api/v1/routes/saved/` | `GET` | No body | **200** with an array of the current user’s saved routes | Yes |
| `/api/v1/routes/saved/` | `POST` | JSON with `route_id` **or** `temporary_route_id` | **201** with a success message; saving a temporary route also returns its new `route_id`; **400** if no ID is provided; **404** if the route is not found | Yes |
| `/api/v1/routes/saved/{route_id}/` | `GET` | Route ID in the URL; no body | **200** with the saved route in `data`; **404** if it is not saved by the current user | Yes |
| `/api/v1/routes/saved/{route_id}/` | `DELETE` | Route ID in the URL; no body | **200** with a deletion message; **404** if it is not saved by the current user | Yes |

#### Generate-route request example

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
  "distance": 2500
}
```

#### Save-temporary-route request example

```http
POST /api/v1/routes/saved/
Content-Type: application/json
Authorization: Token your-token
```

```json
{
  "temporary_route_id": 123
}
```

The temporary route must belong to the authenticated user. To save an existing route instead, send `route_id`.


### Key Algorithms & Component Design

#### 1. Geometric Waypoint Sampling
+ Calculates radius $R = D / (2\pi)$ based on target distance $D$.
+ Samples 2–3 waypoints using bearing angle sets (e.g., $90^\circ, 180^\circ, 270^\circ$).
+ Applies feedback scaling loops if returned API path length exceeds ±10% error margin.

#### 2. Obstacle Parsing Pipeline
+ Elevation: Queries Open-Elevation API for coordinate lists with local SRTM fallback/caching.
+ Signals: Parses guidance text regex and cross-references OSM crossing=traffic_signals nodes.

### Client UI Architecture (Android)

#### Screen Flow
```text
[ SplashScreen ]
       │ (Auto Transition)
       ▼
[ LoginScreen ]
       │ (On Login Success)
       ▼
[ RouteInputScreen ]
       │ (On Generate Click)
       ▼
[ GeneratingScreen ]
       │ (On API Success)
       ▼
[ RouteResultScreen ]
```



## 4. Design Patterns
(will be documented in detail during iteration 5)