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
| v0.3.0 | 2026-11-06 | Iteration 3: aligned the design document with implemented social/community features, run tracking, new API routes, and AI-assisted in-app insights | Anton |
| v0.3.1 | 2026-11-18 | Added field-testing findings and the resulting design changes: GPS/IMU sensor fusion, elevation edge cases, localized place names, route sharing, run-again, and UI fixes | Yewon Lee |

---

## 2. System Design

### System Architecture

RunTime uses a client-server architecture. The backend handles route generation, map data processing, AI-generated briefings, user account data, community features, and run-tracking records.

```text
[ Android App ]  (Jetpack Compose, NAVER Map, Credential Manager for Google sign-in)
      │ (HTTP / REST API, token authentication)
      ▼
[ Django Backend ]
  ├── 1. Street Graph (Seoul OSM walking graph; Overpass API fallback outside Seoul)
  ├── 2. Waypoint Sampler & Router (OSMnx / NetworkX shortest paths)
  ├── 3. Route Features (Open-Meteo elevation, traffic signal counts, slope analysis)
  ├── 4. Scoring (rank candidates and return up to 3 options)
  ├── 5. LLM Briefing (Google Gemini API)
  ├── 6. Place Search (TMAP POI API and place translation services)
  ├── 7. Accounts (registration, login, Google sign-in, logout, profile management)
  ├── 8. Community & Social (shared routes, reviews, runs, groups, and board posts)
  └── 9. Run Tracking (GPS and motion metrics, route summaries, group rankings)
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

The app also uses Open-Elevation and Android location sensors to display route slopes, track runs, and synchronize run summaries with the user profile and social screens.

#### Architectural Rationale

- **Client-server architecture:** The backend handles geometric sampling, OSM data processing, AI calls, social data persistence, and run metrics. This keeps the mobile app focused on map interaction and UX.
- **REST API:** A request-response model fits the workflow: user input is sent to the server, which returns route options, saved route lists, community data, and run summaries.
- **Django backend:** Django provides the ORM, token authentication, model interoperability, and view structure needed for users, routes, groups, board posts, and community activity.
- **TMAP POI integration:** TMAP provides place search suited to Korean locations. Route generation still runs on the OpenStreetMap walking network so the app can control waypoint placement and measure traffic signals and elevation on the same graph.
- **Local street graph:** The Seoul walking graph is now maintained on the server and built via `python manage.py build_street_graph`, reducing dependency on volatile public map services and significantly improving generation speed.
- **Iteration 3 growth:** The production workflow now includes route sharing, route reviews, run tracking, group-based activity, and community board interactions, so the backend supports both route planning and social training features.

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

### Prototype Findings (Iteration 3)

#### 1. Features Tested and Results

- **Run tracking:** The Android app implements a foreground GPS/motion tracking service for start, pause, resume, and stop flows. It records elapsed time, cumulative distance, and current coordinates and supports route summaries for completed sessions.
- **Social route workflows:** Shared routes are now first-class objects in the backend. Users can share a route, review it, filter and rank reviews, and browse route listings within the community tab.
- **Running groups and community board:** The app includes nearby group discovery, group membership, route-specific group chats, and a board for posts, likes, scraps, comments, and reports. Group results also surface rank-based pacing information for members.
- **Profile and my-page workflows:** Users can view profile metadata, saved routes, route runs, and upload/use avatars. My Page supports route naming and delete interactions for saved routes.
- **AI-assisted in-app insight generation:** The system increasingly uses AI-generated route metadata and summary text in the request flow, including route briefings and contextual route/community descriptions.

#### 2. Design Changes Based on Findings

- **Route generation plus social context:** A route no longer exists only as a generated artifact. It can be saved, shared, reviewed, used in a group, and associated with a run summary, which required stronger referencing between route records and community artifacts.
- **Group-first social layer:** Because users can discover and join nearby crews, the app needs route start metadata, distance-from-me calculations, and ranking summaries to help users evaluate a group before joining.
- **Board and moderation design:** The community board required moderation-safe filtering rules, report thresholds, and content metadata such as likes, scraps, comments, and anonymous posts.
- **Run-summary integration:** Completed runs are linked to route records and saved-route state, which makes it possible to surface both route-level and user-level activity in the app without duplicating route geometry.
- **AI as an in-app layer, not only a formatter:** AI-generated text now influences the app experience beyond the route briefing itself, including descriptive route metadata and community-facing summaries.

#### 3. Field Testing Findings and Design Changes

Team members installed the app on real devices and ran the generated routes in person. The following issues were found and fixed:

| Finding | Design change | Commit |
|---|---|---|
| GPS tracking updated slowly and drifted noticeably while running. | Added GPS/IMU sensor fusion (`RunFusion`). Step-detector and rotation-vector sensors update the position between GPS fixes, and each GPS fix corrects it. See *Key Algorithms §7*. | `201d60d` |
| When the start point is already on a slope, a "flat" request could not return a flat route, and all candidates were penalized equally. In flat areas, a "hilly" request returned flat routes with no explanation. | Elevation scoring is now relative to the flattest candidate, stairs count toward hill preference, and the briefing explains when terrain makes the request impossible. See *Key Algorithms §3*. | `fbeb715` |
| Saved and shared routes kept their Korean start/end names after the app language was switched to English. | Routes store English start/end names, and every route response returns names in the request language. The app re-translates already-selected places when the language changes. | `577e73e` |
| The share button on the route result screen did nothing. | The button now opens a menu with two options: share to the community, or share to other apps with a Google Maps route link. Unsaved generated routes can be shared through `temporary_route_id`. | `9960449` |
| Users could not repeat a route they had already run. | Added a "Run again" action to run history and saved-route details. It starts navigation on the same route. The runs API now returns route geometry. | `4c167e8` |
| On the create-group screen, the keyboard covered the "Create" button and could not be dismissed. | Screens apply IME insets so bottom buttons stay above the keyboard. All text fields use a shared "Done hides keyboard" behavior. | `c77acdf` |
| On real devices, the bottom of the run navigation map was rendered black. This did not happen on the emulator. | NaverMap is a SurfaceView, so clipping it to a rounded shape failed on devices. The map is now drawn full size, and a Canvas mask draws the rounded corners on top. | `6dcf50d` |
| Community board posts took too much vertical space. | Board rows use less padding and a one-line preview. | `d492b9f` |

Key lessons:

- **Emulators hide device-specific problems.** Sensor behavior, GPS noise, and SurfaceView rendering could only be checked on real devices, so field runs are now part of our testing process.
- **Language is part of the data model.** Translating only the UI was not enough. Place names must be stored and returned per language.

#### 4. Planned Features for the Next Iteration

- More advanced route and training personalization using user preferences, pace history, and past route behavior.
- Better route quality adjustment based on real user feedback and route review signals.
- Additional mobile polish for navigation, moderation, and activity dashboards.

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

#### Community Route and Review APIs

The platform also exposes community endpoints for shared routes, review posting, and route runs:

- `GET /api/v1/community/routes/` lists shared routes, with sort support (`latest`, `rating`, `reviews`) and optional filtering by route metadata.
- `POST /api/v1/community/routes/` shares a route to the community. It accepts either `route_id` (a saved route) or `temporary_route_id` (a generated route that has not been saved), plus `title` and `description`.
- `GET /api/v1/community/routes/{shared_route_id}/` returns the detailed shared route with review counts and route data.
- `POST /api/v1/community/routes/{shared_route_id}/reviews/` creates a route review with a rating (1–5) and comment text.
- `GET /api/v1/community/routes/{shared_route_id}/reviews/` lists reviews for a shared route.
- `PATCH /api/v1/community/reviews/{review_id}/` edits a user’s own review, and `DELETE /api/v1/community/reviews/{review_id}/` removes it.
- `GET /api/v1/runs/` returns a user’s recorded route runs. Each run includes the route geometry (`route`) so the app can start the same route again.
- `POST /api/v1/runs/` creates a run record from either a route or temporary route using `route_id` or `temporary_route_id`, plus `distance_m` and `duration_s`.

#### Group and Board APIs

The Iteration 3 backend serves social coordination and community-writing flows:

- `GET /api/v1/groups/` lists groups, including “all”, “closing_soon”, and “mine” filters plus radius-based nearby matching.
- `POST /api/v1/groups/` creates a route-based group that stores capacity, meet time, and join deadline data.
- `GET /api/v1/groups/{group_id}/` returns detailed group data, members, route, and ranking information.
- `POST /api/v1/groups/{group_id}/membership/` joins or leaves a group for the current user.
- `GET /api/v1/groups/{group_id}/messages/` and `POST /api/v1/groups/{group_id}/messages/` retrieve and write group chat messages.
- `GET /api/v1/board/posts/` lists community posts and supports search plus filter modes (`all`, `mine`, `scraps`).
- `POST /api/v1/board/posts/` creates a new post, with optional anonymized author display.
- `GET /api/v1/board/posts/{post_id}/` returns detailed post data and comments.
- `POST /api/v1/board/posts/{post_id}/like/`, `scrap/`, and `report/` toggle or create reactions for a post.
- `POST /api/v1/board/posts/{post_id}/comments/` creates a comment, and `/board/comments/{comment_id}/` supports updates and reports.

#### Profile and Localization APIs

- `GET /api/v1/users/my_profile/` returns the logged-in user’s profile.
- `GET /api/v1/users/my_profile/avatar/` and `/api/v1/users/{user_id}/avatar/` manage avatar images.
- `GET /api/v1/places/search/` searches TMAP POIs by keyword. Each result also includes the original Korean `name_ko` and `address_ko`, so the app can translate a selected place again later.
- `GET /api/v1/places/reverse/` resolves coordinates to addresses.
- `GET /api/v1/places/translate/` translates a place `name` and `address` into the requested `language`. The app calls it when the language changes after a place has been selected.

**Response language:** The server picks the response language from the `language` query parameter first, then from the `Accept-Language` header, and otherwise uses Korean. The app adds `Accept-Language` to every request. Routes store both Korean (`start_name`, `end_name`) and English (`start_name_en`, `end_name_en`) place names. Saved-route, shared-route, group, and run responses return the names in the request language, and fall back to Korean when no English name exists. The `backfill_place_names` management command fills in English names for existing routes.

#### Authentication Token Specification

The registration and login endpoints are public. Route generation accepts requests with or without authentication. The profile, saved-route, community, run, group, and board endpoints require authentication.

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
| `/api/v1/users/my_profile/` | GET | No body | **200** with the current user’s username, email, and profile metadata | Yes |
| `/api/v1/users/my_profile/avatar/` | GET/POST | Avatar image upload or retrieval | **200** or **201** with avatar data; **401** if unauthenticated | Yes |
| `/api/v1/users/{user_id}/avatar/` | GET | User ID in URL | **200** with the target user’s avatar metadata or fallback image | Optional |
| `/api/v1/routes/generate/` | POST | JSON: `starting_point` (GeoJSON Point), optional `end_point` (GeoJSON Point), `distance` (integer, meters), `language` (`ko` or `en`), and optional names | **200** with the best route and up to three `options`; **400** for invalid input; **503** if the map server times out | Optional |
| `/api/v1/elevations/` | POST | JSON list of coordinate pairs | **200** with elevation values in the request order; **400** for invalid coordinates; **503** if provider is unavailable | Optional |
| `/api/v1/places/search/` | GET | Query parameters: `keyword`, `language` | **200** with the top TMAP POI search results | No |
| `/api/v1/places/reverse/` | GET | Query parameters: `lat`, `lon` | **200** with reverse geocoded region or place data | No |
| `/api/v1/places/translate/` | GET | Query parameters: `name`, `address`, `language` | **200** with the translated name and address; **400** for a missing or too long name | Optional |
| `/api/v1/routes/saved/` | GET | No body | **200** with an array of saved routes | Yes |
| `/api/v1/routes/saved/` | POST | JSON with `route_id` or `temporary_route_id`, and optional `name` | **201** with a success message and new `route_id`; **400** if neither ID is provided; **404** if the route is not found | Yes |
| `/api/v1/routes/saved/{route_id}/` | GET | Route ID in URL; no body | **200** with the saved route in `data`; **404** if it is not saved by the current user | Yes |
| `/api/v1/routes/saved/{route_id}/` | PATCH | JSON: `name` | **200** with the updated name; **400** if the name is blank | Yes |
| `/api/v1/routes/saved/{route_id}/` | DELETE | Route ID in URL; no body | **200** with a deletion message; **404** if the route is not saved by the current user | Yes |
| `/api/v1/runs/` | GET/POST | For POST: `route_id` or `temporary_route_id`, `distance_m`, `duration_s`, optional `group_id` | **200/201** with run summary and route information; **400** for invalid checks; **404** if route/group not found | Yes |
| `/api/v1/community/routes/` | GET | Query parameters: filter/sort | **200** with a paged or list-based shared route payload | Optional |
| `/api/v1/community/routes/` | POST | JSON: `route_id` or `temporary_route_id`, `title`, `description` | **201** with the shared route; **400** for a missing title or if both or neither ID is provided; **403** if the user has not created, run, or saved the route; **404** if the route is not found; **409** if the route is already shared | Yes |
| `/api/v1/community/routes/{shared_route_id}/` | GET | Shared route ID in URL | **200** with route details, review count, and rating summary | Optional |
| `/api/v1/community/routes/{shared_route_id}/reviews/` | GET/POST | Rating and comment payload for POST | **200/201** with review data | Optional / Yes for POST |
| `/api/v1/community/reviews/{review_id}/` | PATCH/DELETE | Review ID in URL | **200** with the updated/deleted review state | Yes |
| `/api/v1/groups/` | GET/POST | GET filter query; POST route/group metadata | **200/201** with group list or created group | Optional/Yes for POST |
| `/api/v1/groups/{group_id}/` | GET/PATCH/DELETE | Group ID in URL; optional update fields | **200** with route, member, and ranking details | Optional/Yes |
| `/api/v1/groups/{group_id}/membership/` | POST/DELETE | Group ID in URL | **200/201** with membership status | Yes |
| `/api/v1/groups/{group_id}/messages/` | GET/POST | Group ID in URL; message text for POST | **200/201** with message data | Yes |
| `/api/v1/board/posts/` | GET/POST | Search/filter parameters; POST title/body/anonymous | **200/201** with post list or created post | Optional / Yes for POST |
| `/api/v1/board/posts/{post_id}/` | GET/PATCH/DELETE | Post ID in URL | **200** with detailed post and comments | Optional / Yes for mutate |
| `/api/v1/board/posts/{post_id}/like/` | POST/DELETE | Post ID in URL | **200/201** with updated like state | Yes |
| `/api/v1/board/posts/{post_id}/scrap/` | POST/DELETE | Post ID in URL | **200/201** with updated scrap state | Yes |
| `/api/v1/board/posts/{post_id}/report/` | POST | Post ID in URL; `reason` payload | **200/201** with updated report status | Yes |
| `/api/v1/board/posts/{post_id}/comments/` | GET/POST | Post ID in URL; comment payload | **200/201** with comments list or created comment | Optional / Yes for POST |
| `/api/v1/board/comments/{comment_id}/` | PATCH/DELETE | Comment ID in URL | **200** with updated/deleted comment state | Yes |
| `/api/v1/board/comments/{comment_id}/report/` | POST | Comment ID in URL; `reason` payload | **200** with updated report status | Yes |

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
- **Score:** `1.0 × elevation gain (m) + 10 × traffic signals + 5 × distance error (%)`. Lower scores are better. The system scores candidates within 15% of the target distance and returns the top three. The weights are currently fixed; LLM-based weight adjustment is planned for future tuning.
- **Elevation edge cases (added after field testing):** The climb term in the score depends on whether the user wants to avoid hills or look for them.
  - **Avoiding hills, start already on a slope:** Each route's relief is `(total gain + total loss) / 2`. The climb term is that relief minus the relief of the flattest candidate. Slope that no candidate can avoid is therefore not counted. If every candidate has at least 10 m of relief per km, the briefing adds a note: "The start is on a slope, so a fully flat route wasn't possible."
  - **Looking for hills, flat area:** Hill amount = sustained uphill gain + 4 m for each flight of stairs (`highway=steps`) on the route, capped at 40 m per km. If every candidate has less than 5 m of hill per km, the climb term is set to 0, and the briefing adds a note: "There are hardly any hills nearby, so this route is mostly flat."
  - **Climb order on loops:** If a loop's climbing is mostly in the second half, the route is reversed so the runner climbs first.
  - **Noisy elevation data:** Spikes of more than 10 m that last up to three samples are replaced by linear interpolation before the gain is calculated.

#### 4. LLM Briefing Pipeline

- Uses `gemini-3.1-flash-lite` to generate a two- or three-sentence pre-run briefing in Korean or English. The briefing uses measured distance, elevation gain, traffic signals, and uphill sections. Briefings for the three route options are generated in parallel.
- If the LLM API is unavailable, the system uses structured fallback templates. Elevation details are omitted when elevation data is unavailable.
- In Iteration 3, the LLM is also used for route descriptions, community-facing metadata, and localized route explanations that enrich the app beyond the original briefing flow.

#### 5. Slope Colors (App, PR #19)

- The app retrieves elevation data along the route using Open-Elevation, divides the route into segments, and calculates each segment’s slope using the actual distance between points.
- Each segment is colored according to its slope:
  - **5% or more:** Red (steep uphill)
  - **2.5% to less than 5%:** Yellow (moderate uphill)
  - **-2.5% to less than 2.5%:** Green (nearly flat)
  - **Below -2.5%:** Blue (downhill)
- If elevation data is unavailable, the route is shown in its default color.

#### 6. Run Tracking and Social Ranking Logic

- **Run tracking:** A foreground service tracks live location and motion data, measures elapsed time and distance, and publishes metrics to the app while allowing pause/resume flows.
- **Route-run records:** Completed runs are stored with route ID, duration, distance, and optional group association so they can be displayed in the user’s profile or used to generate route rankings.
- **Group ranking:** Group members are ranked by pace for completed distances above a threshold, and the system surfaces ranking results in the group detail screen.
- **Community route ranking:** Shared routes are ranked by rating averages, review counts, and recency so the app can highlight higher-quality community routes.
- **Run again:** A run history item or saved route can start navigation directly with the same route geometry, distance, route ID, and start name.

#### 7. GPS/IMU Sensor Fusion (App, added after field testing)

GPS alone was too slow and too noisy during real runs, so `RunFusion` combines GPS with the phone's motion sensors. The foreground service requests high-accuracy location every 1 s (500 ms at the fastest) and listens to two sensors:

- **Step detector:** Each detected step moves the position forward by one stride. The speed is based on the steps in the last 5 seconds multiplied by the stride length.
- **Rotation vector:** Gives the direction the phone is facing (yaw). When the step detector moves the position forward, it moves in this direction plus a learned heading offset.

Each GPS fix corrects the predicted position with a one-dimensional Kalman update. The fix's accuracy squared is its measurement variance, and every predicted step adds uncertainty to the position.

- **Fix filtering:** Fixes less accurate than 50 m are ignored. Fixes within 15 m are also used for calibration.
- **Online calibration:** After every 50 m and 30 steps, the stride length is updated from the GPS distance (limited to 0.4–2.0 m). The heading offset is updated from the GPS bearing while the runner moves faster than 1.5 m/s.
- **Outlier rejection:** GPS movements shorter than 1.5 m (standing still) and jumps faster than 8 m/s are not used for calibration or for GPS-based distance.
- **Fallback:** The app uses GPS only if the device has no step detector, the `ACTIVITY_RECOGNITION` permission is denied, or the runner has moved 100 m with no detected steps.

---

### Client UI Architecture (Android)

<img alt="image" src="https://github.com/user-attachments/assets/6b3c8d79-1a74-40af-96df-2cad27941a52" />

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
│          (3 option boxes, slope-colored map, briefing)
│                        │
│        ┌───────────────┼───────────────┐
│        │               │               │
│        ▼               ▼               ▼
│ [ SavedRoutes ]   [ CommunityScreen ]  [ RunTracking ]
│ (MyPage)         (Shared routes /    (GPS + metrics)
│  / Rename /      groups / board)      / route summary
│  Swipe-to-Delete)                         │
│                                           ▼
│                                    [ GroupDetailScreen ]
│                                    / [ BoardDetail ]
│                                            
└─── (Log-out / session expired) ─────► [ LoginScreen ]
```

Additional flows added after field testing:

- **Run again:** From the run history in `MyPage`, or from `SavedRouteDetail`, the "Run again" button goes directly to `RunNavigation` on the same route.
- **Share:** From `RouteResultScreen`, the share button can open `ShareRouteDialog`, which posts the route to the community and then opens the shared route's detail screen. It can also open the Android share sheet with a Google Maps link. Users who are not logged in are asked to log in first.

UI implementation rules from field testing:

- **Keyboard:** The root layout consumes window insets and form screens apply `imePadding()`, so bottom action buttons stay visible above the keyboard. Text fields use a shared helper (`doneKeyboardOptions` / `hideKeyboardActions`) so that pressing Done hides the keyboard and clears focus.
- **Map corners:** NaverMap must not be clipped with a rounded `Surface`, because this renders black on real devices. Rounded corners are drawn with a Canvas mask on top of the map.

The Iteration 3 UI is no longer limited to route generation. It now includes a community tab, route sharing and reviews, group discovery and chat, board posts with moderation, saved-route management, and profile-based route and run history. The app is designed as a full route-planning + training-social flow centered around the route result screen and the My Page/community tab.

---

## 4. Design Patterns

*(To be documented in detail during Iteration 5.)*