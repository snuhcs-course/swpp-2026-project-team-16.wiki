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
| v0.4.0 | 2026-11-18 | Iteration 4: run coaching (running style, run plan, run report, next-run recommendation), free runs, off-route detection and auto-pause, follow and user profiles, private groups and invites, push notifications, running calendar, weather briefing, route recommendation, challenges and quests, and Render deployment. Corrected the scoring section to describe preference-based weights and signalized-crossing counting from Seoul crosswalk data | Yewon Lee |
| v0.4.1 | 2026-11-18 | Google sign-in now signs up new users instead of returning 404 | Yewon Lee |
| v0.4.2 | 2026-11-18 | Merged the Distance and Destination guidance modes into one Route mode with an optional destination | Yewon Lee |
| v0.4.3 | 2026-11-18 | Runs keep going when the run screen is closed; added the "Running" bar and moved route progress and off-route tracking to `RunViewModel` | Yewon Lee |
| v0.4.4 | 2026-11-18 | Moved theme, language, and log out into Settings; moved the notification bell from My Page to the Calendar, Community, and Challenge tabs | Yewon Lee |
| v0.5.0 | 2026-11-20 | Updated to the current `iteration-4-demo`: pace maker (pace range, pace sections, slow/fast alerts), voice guidance, GPS-accuracy-aware off-route detection, U-turn guidance, new auto-pause timing, Google Places for English place search, and consent-based telemetry with a staff dashboard. Fixed the place search parameter (`q`) | Yewon Lee |
| v0.5.1 | 2026-11-20 | Route and uphill voice cues moved from the run screen to `RunViewModel`, so they keep playing after the runner leaves the run screen | Yewon Lee |
| v0.6.0 | 2026-11-24 | Added live AI coaching after kilometer splits, documented its API/data flow and failure behavior, updated the current architecture and database relationships, and documented implemented design patterns | SoonYoung Park |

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
  ├── 6. Place Search (TMAP POI API for Korean, Google Places API for English, place translation)
  ├── 7. Accounts (registration, login, Google sign-in, logout, profile management)
  ├── 8. Community & Social (shared routes, reviews, runs, groups, board posts, follow, invites)
  ├── 9. Run Tracking (GPS and motion metrics, route summaries, group rankings)
  ├── 10. Run Coach (running style, LLM run plan with pace sections, run report, next-run recommendation)
  ├── 11. Live Run Coach (per-kilometer context validation and short Gemini coaching cue)
  ├── 12. Recommendation (personalized and popular sorting of shared routes)
  ├── 13. Weather (Open-Meteo forecast and air quality briefing)
  ├── 14. Challenges (distance goals, streaks, personal bests, lifetime quests)
  ├── 15. Notifications (in-app notification list and FCM push)
  └── 16. Telemetry (opt-in anonymous app events and a staff-only dashboard)
```

```mermaid
flowchart LR
    subgraph Frontend["Frontend"]
        Android["Android App"]
    end

    subgraph Backend["Backend"]
        Django["Django REST API"]
        DB[("PostgreSQL (Render) / SQLite (local)")]
        Django <--> DB
    end

    subgraph ThirdParty["Third-Party APIs"]
        OSM["OpenStreetMap"]
        Overpass["Overpass API"]
        OpenMeteo["Open-Meteo (elevation, forecast, air quality)"]
        TMAP["TMAP POI API"]
        Places["Google Places API (New)"]
        Gemini["Google Gemini API"]
        Google["Google Sign-In"]
        FCM["Firebase Cloud Messaging"]
    end

    Android <-->|"REST API"| Django
    FCM -->|"push"| Android

    Django <--> OSM
    Django <--> Overpass
    Django <--> OpenMeteo
    Django <--> TMAP
    Django <--> Places
    Django <--> Gemini
    Django <--> Google
    Django -->|"send"| FCM
```

The app also uses Open-Elevation and Android location sensors to display route slopes, track runs, and synchronize run summaries with the user profile and social screens. Rule-based navigation, hill, pace, and kilometer-summary cues are spoken with Android's on-device `TextToSpeech`. At each completed kilometer, the app additionally requests a short AI coaching cue from the backend; the returned text is spoken locally.

#### Architectural Rationale

- **Client-server architecture:** The backend handles geometric sampling, OSM data processing, AI calls, social data persistence, and run metrics. This keeps the mobile app focused on map interaction and UX.
- **REST API:** A request-response model fits the workflow: user input is sent to the server, which returns route options, saved route lists, community data, and run summaries.
- **Django backend:** Django provides the ORM, token authentication, model interoperability, and view structure needed for users, routes, groups, board posts, and community activity.
- **LLM boundary:** Gemini calls are made only by the Django backend through `api/route_algorithm/llm.py`; the current default model is `gemini-3.1-flash-lite` and can be overridden with `GEMINI_MODEL`. The Google API key remains a server environment variable.
- **Place search by language:** Korean searches use TMAP, which suits Korean locations. English searches use the Google Places API, which returns English and Korean names directly. Before this, English results were translated by Gemini in the request path, which took 4–8 seconds.
- **TMAP POI integration:** TMAP provides place search suited to Korean locations. Route generation still runs on the OpenStreetMap walking network so the app can control waypoint placement and measure traffic signals and elevation on the same graph.
- **Local street graph:** The Seoul walking graph is now maintained on the server and built via `python manage.py build_street_graph`, reducing dependency on volatile public map services and significantly improving generation speed.
- **Iteration 3 growth:** The production workflow now includes route sharing, route reviews, run tracking, group-based activity, and community board interactions, so the backend supports both route planning and social training features.
- **Iteration 4–5 growth:** The app covers the training loop: plan a run, follow rule-based navigation and pace guidance, receive a data-grounded AI cue after each kilometer, review the run, and get a next-run recommendation. Social features (follow, invites, notifications) and daily-use features (calendar, weather, challenges) support use between runs.
- **Deployment (Render):** The backend runs on Render as a gunicorn web service (1 worker, 4 threads, 120 s timeout) with a managed PostgreSQL database (`DATABASE_URL`, read with `dj-database-url`). WhiteNoise serves static files. The build script downloads the prebuilt Seoul street graph from a GitHub release, checks its SHA-256 hash, and unzips it, so the server does not need to build the graph itself. Secrets (Google, Google Places, Gemini, TMAP, Firebase) are set as Render environment variables. The Render service deploys from the demo branch configured in the Render service settings. The deployment branch is an operational setting and should match the branch used for the final demo.

---

### Design Evolution by Iteration

This section records decisions that explain the current architecture. Test plans, test cases, and test results are maintained in the separate Testing Documentation.

#### Iteration 1: Route Generation Foundation

- Replaced mock routes with routes computed on OpenStreetMap walking streets and added TMAP place search.
- Added optional point-to-point routing through `end_point`; without a destination, the algorithm generates a loop.
- Added `is_shortest_path` so the app can explain when the requested distance cannot be achieved and a shortest-path fallback is returned.
- Kept LLM briefings on the backend, with a template fallback when the provider is unavailable.

#### Iteration 2: Local Street Graph and Route Features

- Replaced runtime dependence on public Overpass downloads for Seoul with a prebuilt local walking graph. This makes route generation less dependent on public-server availability.
- Added server-side elevation data for route scoring and briefing, and client-side elevation profiles for slope coloring.
- Added candidate scoring for distance fit, elevation, and signalized crossings. Seoul crossing data is maintained with the graph so route candidates can be compared using the same source.
- Added a ground-truth route dataset and command as a repeatable way to compare computed route attributes with manually checked values; its measurements and test results are documented separately.

#### Iteration 3: Run and Community Data Model

- Expanded `Route` from a generated display object into a reusable entity that can be saved, shared, reviewed, associated with a run, and attached to a running group.
- Added route-run records and community entities rather than duplicating route geometry in each screen feature.
- Added GPS/IMU sensor fusion and route-progress tracking for active runs. Field-device rendering constraints led to drawing a Canvas mask over the Naver map rather than clipping the underlying `SurfaceView`.
- Stored localized route names so changing the app language does not leave saved/shared routes with stale display names.

#### Iteration 4: Training and Community Workflows

- Added running-style profiles, LLM-generated run plans, editable pace sections, post-run reports, and next-run recommendations.
- Added rule-based pace alerts, turn/hill voice cues, kilometer summaries, off-route detection, and automatic pause/resume. Tracking and guidance run independently of whether the run screen is currently visible.
- Added free runs, run history, route recommendations, weather, challenges, private groups, invites, profiles, notifications, and consent-based telemetry.
- Separated English place search into Google Places while retaining TMAP for Korean POI search, avoiding an LLM translation call for each English autocomplete result.
- Field feedback led to GPS-accuracy-aware off-route thresholds, rejoin detection, stop-aware slow-pace alerts, and removal of inferred run-type labels from the user-facing plan.

#### Iteration 5: Live Run AI Coaching

- Added one backend LLM request at each completed kilometer. The request contains split pace history, elapsed time and distance, the active plan and next pace target, and nearby uphill summaries.
- Kept GPS tracking, route matching, pause/resume, rule-based turn and hill cues, and kilometer split announcements local to Android. LLM latency cannot block those functions.
- The backend validates and reduces the request to numeric running facts, builds a short Korean or English prompt, limits the response to a short spoken message, and returns an error if the model request fails. The app then skips the AI cue while preserving the ordinary split announcement.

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

`POST /api/v1/auth/google/` accepts `{"credential": "<Google ID token>"}`. If an account with that email exists, it returns **200** with the same data as the log-in endpoint. If no account uses the email, it signs the user up and returns **201** with the same data (Iteration 4). The new account has no password. Its username is the part of the email before `@` with invalid characters removed, and its nickname is the Google profile name. If either is already taken, a number is added (for example `runner2`). The endpoint returns **401** for an invalid token or an unverified email, and **409** if multiple accounts use the email.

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

#### Run Coaching APIs (Iteration 4)

- `GET` / `PUT /api/v1/users/my_profile/running_style/` reads or updates the running style: `purpose` (`fitness`, `race`, `weight`), `run_types` (any of `recovery`, `easy`, `long`, `tempo`, `interval`), `comfortable_pace_s` (180–900 s/km), `weekly_runs` (1–7), and `note` (up to 200 characters).
- `POST /api/v1/runs/plan/` takes `text` (the goal, up to 200 characters), an optional `distance_m`, an optional target pace range (`pace_min_s` and `pace_max_s`, both or neither, 120–900 s/km), and optional `alert_on_slow` and `alert_on_fast` booleans. It returns a plan: `run_type`, `distance_m`, `pace_min_s`, `pace_max_s`, `intensity`, `route_preferences`, `summary`, `alert_on_slow`, `alert_on_fast`, and `pace_segments` (up to 12 non-overlapping `{start_m, end_m, pace_min_s, pace_max_s}`). A pace range in the request is kept unchanged. Login is optional; anonymous users get a default running style.
- `POST /api/v1/runs/` accepts the edited plan, including `pace_segments`, and checks that the sections fit inside the plan's distance and do not overlap.
- `POST /api/v1/runs/` now also accepts `path` (for free runs, instead of a route ID), `plan`, `splits` (up to 60 per-km durations), `off_route_count`, `off_route_seconds`, and `start_name`. It returns **201** with `{id, route_id, shared_route_id}`. Each run in `GET /api/v1/runs/` includes `source` (`generated` or `free`).
- `GET /api/v1/runs/{run_id}/report/` returns the run report: distance, duration, average pace, splits with a status (`fast`, `slow`, `in_range`) and difference from the plan, off-route summary, the plan, a coach `comment`, and a `recommendation` for the next run (`rest_days`, `reason`, `plan`). The report is cached on the run and rebuilt when the request language changes.
- `PATCH /api/v1/runs/{run_id}/` sets a post-run `rating` (1–5).

#### Live Run Coaching API (Iteration 5)

- `POST /api/v1/runs/live-coaching/` creates a short coaching cue for the next kilometer. The endpoint is called once per completed kilometer, up to 60 km per run.
- The app sends `completed_km`, `distance_m`, `elapsed_s`, `split_paces_s` (completed one-kilometer paces in seconds per kilometer), `plan` (optional), `next_target_pace_min_s`, `next_target_pace_max_s`, and `upcoming_hills` (at most five `{distance_ahead_m, length_m}` summaries).
- Within `plan`, the backend uses only `distance_m`, `pace_min_s`, `pace_max_s`, and up to 12 `{start_m, end_m, pace_min_s, pace_max_s}` pace segments. It validates numeric ranges and drops unrelated plan fields before prompt construction. The request does not need raw GPS coordinates or the runner's original free-text goal.
- Successful response: `{"status":"success","data":{"message":"다음 구간도 차분한 호흡으로 이어가세요."}}`. Invalid input returns **400**; provider or response-validation failure returns **503** with a generic message.
- The endpoint is rate-limited to 12 requests per minute. The live-coaching Gemini request has an 8-second timeout and no retry. It does not create a database record.
- The Android client uses `ApiService.liveRunCoaching`, `LiveRunCoachRequest` / `LiveRunCoachResponse`, and `CoachRepository.liveRunCoaching` to make the request and unwrap the standard API envelope.

#### Follow, Profile, and Invite APIs (Iteration 4)

- `GET /api/v1/users/{username}/profile/` returns a public profile: nickname, status message, avatar, follower and following counts, `is_following`, and up to 20 of the user's shared routes, upcoming hosted groups, and non-anonymous posts.
- `POST` / `DELETE /api/v1/users/{username}/follow/` follows or unfollows a user. Following yourself returns **400**.
- `GET /api/v1/users/{username}/followers/` and `/following/` list users.
- **Following filter:** `filter=following` on shared routes, groups, and board posts keeps only items by users the caller follows. Anonymous posts are excluded.
- **Private groups:** `POST /api/v1/groups/` accepts `is_private` and a `password` (4–20 characters, stored hashed). Joining a private group requires the password unless the user has an invite. Non-members do not see the member list or ranking of a private group.
- `GET` / `POST /api/v1/groups/{group_id}/invites/` lists the caller's mutual followers or invites one of them. Only members can invite, and only mutual followers can be invited.
- `GET /api/v1/invites/` lists the caller's invites. `DELETE /api/v1/invites/{invite_id}/` declines one. To accept, the user joins the group with the normal membership endpoint, and the invite is removed.
- **Unique nicknames:** A nickname cannot match another user's nickname or username (case-insensitive). Registration and profile updates return **400** if it is taken.
- **Account deletion:** `DELETE /api/v1/users/my_profile/` with `{password}` deletes the account and everything it owns. Routes the user created are kept without an owner.

#### Notification APIs (Iteration 4)

- `GET /api/v1/notifications/` returns `unread_count` and the latest 50 notifications.
- `POST /api/v1/notifications/read/` marks one notification (`id`) or all notifications as read.
- `GET` / `PUT /api/v1/users/my_profile/notification_settings/` reads or updates on/off settings for each notification type. All types are on by default.
- `POST` / `DELETE /api/v1/devices/` registers or removes an FCM device token.

#### Weather, Challenge, and Recommendation APIs (Iteration 4)

- `GET /api/v1/weather/?lat=&lng=` returns current weather (temperature, feels-like, humidity, wind, rain chance, condition), air quality (PM10, PM2.5, grade), and a running tip for each. It returns **503** if the forecast is unavailable.
- `GET /api/v1/challenges/?tz=` returns distance goals and progress for the current week and month, the current and best streak, totals, personal bests, and quests. The time zone defaults to `Asia/Seoul`.
- `PUT /api/v1/challenges/goals/` sets `weekly_goal_m` and `monthly_goal_m` (0–1,000,000).
- `GET /api/v1/community/routes/` now supports `sort=recommended` and `sort=popular` in addition to `latest`, `rating`, and `reviews`. With `recommended`, optional `lat` and `lng` are used for distance, and each route includes `distance_from_me_m` and a `recommend_reason`.
- The running calendar has no endpoint of its own. The app builds it from `GET /api/v1/runs/` and the user's groups.

#### Telemetry APIs (Iteration 4)

- `POST /api/v1/telemetry/events/` accepts a batch of up to 25 events and returns **202** with `{"accepted": <count>}`. Each event has only `event_name`, `outcome`, optional `duration_ms` (0–600,000), optional `failure_category`, and `app_version`. Unknown keys are rejected, the body is limited to 16 KB, and the endpoint allows 20 requests per minute. Events are not linked to a user, even when the request has a login token.
  - `event_name`: `route_generation`, `place_search`, `authentication`, `pace_plan`, `run_session`, `run_report`, or `app_crash`.
  - `outcome`: `started`, `succeeded`, or `failed` for operations; `started`, `completed`, or `failed` for runs; `crashed` for crashes.
  - `failure_category` (only for failed or crashed events): `network`, `server`, `validation`, `no_results`, `permission`, or `unknown`.
- `GET /telemetry/dashboard/` is a staff-only web page (Django login with `is_staff`). It shows task outcomes, failure categories, latency, and crash counts by app version. The app's login token does not give access.
- `python manage.py purge_telemetry_events --days 90` deletes events older than 90 days.

#### Authentication Token Specification

The registration and login endpoints are public. Route generation, run plans, and weather accept requests with or without authentication. The telemetry endpoint ignores authentication. The profile, saved-route, community, run, group, board, follow, invite, notification, and challenge endpoints require authentication for writes and personal data.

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
| traffic_light_count | Integer or null | Number of signalized crossing events on the route (see Key Algorithms §3); `null` when the route is outside the Seoul crosswalk data. |
| elevation_gain_m | Integer or null | Total elevation gain; `null` if the lookup fails. |
| score | Float or null | Route ranking score; lower scores are better. |

#### Endpoint Reference

| Endpoint | Method | Request | Response | Authentication |
|---|---|---|---|---|
| `/api/v1/auth/register/` | POST | JSON: `username`, `email`, `password` | **201** with user details and token; **400** for missing fields, invalid email, password under 8 characters, or an existing username/email | No |
| `/api/v1/auth/login/` | POST | JSON: `username`, `password` | **200** with user details and token; **400** for missing fields; **401** for invalid credentials | No |
| `/api/v1/auth/google/` | POST | JSON: `credential` (Google ID token) | **200** with user details and token; **201** after creating an account for a new email; **401** for an invalid token; **409** if multiple accounts use the email | No |
| `/api/v1/auth/logout/` | POST | No body | **200**; deletes the user’s token | Yes |
| `/api/v1/users/my_profile/` | GET | No body | **200** with the current user’s username, email, and profile metadata | Yes |
| `/api/v1/users/my_profile/avatar/` | GET/POST | Avatar image upload or retrieval | **200** or **201** with avatar data; **401** if unauthenticated | Yes |
| `/api/v1/users/{user_id}/avatar/` | GET | User ID in URL | **200** with the target user’s avatar metadata or fallback image | Optional |
| `/api/v1/routes/generate/` | POST | JSON: `starting_point` (GeoJSON Point), optional `end_point` (GeoJSON Point), `distance` (integer, meters), `language` (`ko` or `en`), optional `preferences` and `preference_text`, and optional names | **200** with the best route and up to three `options`; **400** for invalid input or conflicting preferences; **503** if the map server times out | Optional |
| `/api/v1/elevations/` | POST | JSON list of coordinate pairs | **200** with elevation values in the request order; **400** for invalid coordinates; **503** if provider is unavailable | Optional |
| `/api/v1/places/search/` | GET | Query parameters: `q`, `language` | **200** with the top results: TMAP POI for Korean, Google Places for English (TMAP and Gemini as a fallback) | No |
| `/api/v1/places/reverse/` | GET | Query parameters: `lat`, `lon` | **200** with the nearest place; Google Places for English, TMAP for Korean | No |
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
| `/api/v1/users/my_profile/` | DELETE | JSON: `password` | **200**; deletes the account; **403** for a wrong password | Yes |
| `/api/v1/users/my_profile/running_style/` | GET/PUT | PUT: `purpose`, `run_types`, `comfortable_pace_s`, `weekly_runs`, `note` | **200** with the running style; **400** for invalid values | Yes |
| `/api/v1/runs/plan/` | POST | JSON: `text`, optional `distance_m`, `pace_min_s`, `pace_max_s`, `alert_on_slow`, `alert_on_fast` | **200** with the run plan and `pace_segments`; **400** for missing or long text, an invalid pace range, or non-boolean alert settings | Optional |
| `/api/v1/runs/{run_id}/` | PATCH | JSON: `rating` (1–5) | **200**; **400** for an invalid rating; **404** if not the caller's run | Yes |
| `/api/v1/runs/{run_id}/report/` | GET | Run ID in URL | **200** with the run report; **404** if not the caller's run | Yes |
| `/api/v1/users/{username}/profile/` | GET | Username in URL | **200** with the public profile; **404** for an unknown user | Optional |
| `/api/v1/users/{username}/follow/` | POST/DELETE | Username in URL | **200** with follow counts; **400** for self-follow; **404** for an unknown user | Yes |
| `/api/v1/users/{username}/followers/`, `/following/` | GET | Username in URL | **200** with a user list | Optional |
| `/api/v1/groups/{group_id}/invites/` | GET/POST | POST: `username` | **200/201**; **403** if not a member or not a mutual follower; **400** if already a member or the group is closed | Yes |
| `/api/v1/invites/` | GET | No body | **200** with the caller's invites | Yes |
| `/api/v1/invites/{invite_id}/` | DELETE | Invite ID in URL | **200**; **404** if not the caller's invite | Yes |
| `/api/v1/notifications/` | GET | No body | **200** with `unread_count` and items | Yes |
| `/api/v1/notifications/read/` | POST | Optional `id` | **200** with `unread_count` | Yes |
| `/api/v1/users/my_profile/notification_settings/` | GET/PUT | PUT: `{type: bool}` | **200** with settings; **400** for unknown types | Yes |
| `/api/v1/devices/` | POST/DELETE | JSON: `token` | **201/200**; **400** for a missing or long token | Yes |
| `/api/v1/weather/` | GET | Query parameters: `lat`, `lng` | **200** with the weather briefing; **400** for invalid coordinates; **503** if unavailable | No |
| `/api/v1/challenges/` | GET | Query parameter: `tz` | **200** with goals, streak, personal bests, and quests | Yes |
| `/api/v1/challenges/goals/` | PUT | JSON: `weekly_goal_m`, `monthly_goal_m` | **200**; **400** for invalid values | Yes |
| `/api/v1/telemetry/events/` | POST | JSON: `events` (up to 25) | **202** with `accepted`; **400** for invalid events or unknown keys; **413** for a body over 16 KB; **429** when rate-limited | No |
| `/telemetry/dashboard/` | GET | Django web login | HTML dashboard; staff only | Staff |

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
  "language": "en",
  "preferences": ["few_signals"],
  "preference_text": "Avoid big hills, I ran a race yesterday"
}
```

---

### Database Model and Relationships

Django models use the configured relational database (PostgreSQL on Render and SQLite for local development). Route geometry, pace plans, run splits, run reports, profile preferences, and notification preferences are stored in JSON fields where the shape can evolve without adding a column for each nested value. Live kilometer-coaching requests and responses are transient and are not persisted as separate records. `TelemetryEvent` is intentionally not linked to a user or device.

```mermaid
erDiagram
    USER ||--o| PROFILE : has
    USER o|--o{ ROUTE : creates
    USER ||--o{ USER_SAVED_ROUTE : saves
    ROUTE ||--o{ USER_SAVED_ROUTE : saved_as
    USER ||--o{ ROUTE_RUN : records
    ROUTE ||--o{ ROUTE_RUN : used_for
    RUNNING_GROUP o|--o{ ROUTE_RUN : groups
    ROUTE ||--o| SHARED_ROUTE : published_as
    USER ||--o{ SHARED_ROUTE : shares
    SHARED_ROUTE ||--o{ ROUTE_REVIEW : receives
    USER ||--o{ ROUTE_REVIEW : writes
    ROUTE ||--o{ RUNNING_GROUP : hosts
    USER ||--o{ RUNNING_GROUP : hosts
    RUNNING_GROUP ||--o{ GROUP_MEMBER : has
    USER ||--o{ GROUP_MEMBER : joins
    RUNNING_GROUP ||--o{ GROUP_MESSAGE : contains
    USER ||--o{ GROUP_MESSAGE : sends
    RUNNING_GROUP ||--o{ GROUP_INVITE : receives
    USER ||--o{ GROUP_INVITE : invited_by
    USER ||--o{ GROUP_INVITE : invited_user
    USER ||--o{ POST : authors
    POST ||--o{ COMMENT : has
    USER ||--o{ COMMENT : writes
    USER ||--o{ POST_LIKE : creates
    POST ||--o{ POST_LIKE : receives
    USER ||--o{ POST_SCRAP : creates
    POST ||--o{ POST_SCRAP : saved_by
    USER ||--o{ POST_REPORT : creates
    POST ||--o{ POST_REPORT : reported_as
    USER ||--o{ COMMENT_REPORT : creates
    COMMENT ||--o{ COMMENT_REPORT : reported_as
    USER ||--o{ FOLLOW : follows_as_follower
    USER ||--o{ FOLLOW : followed_as_followee
    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ DEVICE_TOKEN : registers
    TELEMETRY_EVENT {
        string event_name
        string outcome
        int duration_ms
        string app_version
        datetime received_at
    }
    ELEVATION_CACHE {
        string coordinate_key PK
        float elevation_m
        datetime cached_at
    }
```

`ElevationCache` is keyed by rounded coordinates and is independent of user-owned route data. `TelemetryEvent` is an aggregate event record without user, device, location, or free-text columns. Django's built-in user model is shown as `USER`; many-to-many relations such as group membership, follows, and post reactions are implemented with explicit through models.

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
- **Traffic signals (signalized crossing events):** OSM signal tags turned out to be incomplete (see Iteration 2 findings), so the system now uses Seoul's official crosswalk inventory instead. This is the Seoul Open Data Plaza dataset of intersections and crosswalks, filtered to about 13,500 crosswalks that have a pedestrian signal.
  - **Matching:** The route and the crosswalks are projected to EPSG:5186 (meters). A crosswalk matches if the route passes within 15 m of it. A 100 m grid index keeps the lookup fast.
  - **Counting:** Crosswalks with the same intersection ID that the route reaches within 30 m of each other count as one crossing event. If the route comes back to the same intersection later, it counts again.
  - **Coverage:** If the route is not fully inside the Seoul boundary, the count is `null` ("unknown") instead of 0. A `null` count adds nothing to the score.
- **Score:** `w_climb × climb (m) + w_signal × signalized crossings + w_distance × distance error (%)`, with default weights 1.0, 10, and 5. Lower scores are better. The system scores candidates within 15% of the target distance and returns the top three. The climb term follows the elevation edge-case rules below.
- **Preference weights:** `POST /api/v1/routes/generate/` accepts `preferences` (a list of options) and `preference_text` (free text, up to 200 characters). Each default weight is multiplied by a multiplier:

  | Option | Multiplier |
  |---|---|
  | `flat` | climb × 3 |
  | `hills` | climb × −1 (prefers climbing) |
  | `few_signals` | signals × 3 |
  | `exact_distance` | distance × 3 |

  - `flat` and `hills` cannot be selected together (**400**).
  - If `preference_text` is given, Gemini reads it together with the selected options and returns the three multipliers as JSON (8 s timeout, no retry). The values are clamped to these ranges: climb −2 to 3, signals 0 to 3, distance 0.5 to 3.
  - If the LLM fails or returns invalid JSON, the multipliers from the selected options are used.
  - The multipliers are resolved in parallel with candidate generation.
  - The run plan's `route_preferences` (Key Algorithms §8) are sent as `preferences`.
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

#### 8. Run Plan and Coaching (Iteration 4)

- **Run plan:** Gemini reads the goal text with the user's running style and returns the run type, distance, any explicit pace, pace sections, route preferences, intensity, and a summary (10 s timeout, no retry).
- **Pace band:** If the request has a pace range (the app sends the range from the pace maker slider, 5:30–6:30 /km by default), that range is used unchanged. Otherwise, the band is the comfortable pace (default 6:30/km) plus an offset for the run type, limited to 2:00–15:00/km:

  | Run type | Pace band (relative to comfortable pace) |
  |---|---|
  | recovery | +20 to +50 s/km |
  | easy | −10 to +20 s/km |
  | long | 0 to +30 s/km |
  | tempo | −60 to −30 s/km |
  | interval | −90 to −60 s/km |

  If the goal names a pace, the band is that pace ±10 s. The distance selected in the app always overrides the LLM. Recovery runs default to the `flat` route preference. The plan's route preferences are passed to route generation.
- **Run type is internal:** The run type is used only for the pace table and the next-run rules. The prompt tells Gemini to choose a type only when the runner names one (otherwise `easy`), and not to name a type in the summary. The app does not show run type labels.
- **Pace sections:** When the goal describes paces for parts of the run ("last 1 km at 5:00"), Gemini returns sections with `start_km`, `end_km`, and `pace_s`, computed from the selected total distance. Each becomes a band of `pace_s` ± 30 s. Sections that overlap, fall outside the distance, or exceed 12 make the LLM result invalid, and the fallback plan is used. Runners can edit, add, and delete sections in the app before the run.
- **Fallback:** If the LLM fails, keywords pick the run type (recovery > interval > tempo > long, otherwise easy), and a regex reads the distance (`5km`, `5k`, `5킬로`).
- **Run report:** The app records a timestamp every 1 km. Each split (and a final partial split of at least 200 m) is marked `fast`, `slow`, or `in_range` against the band of the pace section that contains the split's midpoint, or the overall band if there is none. Gemini writes a 2–3 sentence coach comment. A template is used if the LLM fails. The pace chart shows a green target band, a dot for each split's pace, and a vertical scale that extends one minute beyond the target range. Each split row shows its target range.
- **Next-run recommendation:** Gemini gets the running style, the plan, this run, and up to 10 runs from the last 14 days, and returns the next run type, distance (1–42 km), rest days (0–3), and a reason. If it fails, these rules are used:
  - After a tempo, interval, or long run: a recovery run of min(0.8 × distance, 5 km) after 1 rest day.
  - After a recovery run: an easy run 1 km longer.
  - Otherwise: a tempo run if the style includes tempo, or else an easy run of 1.1 × distance.
- From the report, "Make a route for this run" generates a route for the recommended plan.

#### 9. Guidance Modes, Off-Route Detection, and Auto-Pause (Iteration 4)

- **Guidance modes:** `FREE` (no route) and `ROUTE` (default). In `ROUTE` mode, the destination is optional: if it is empty, the app requests a loop from the start; if it is selected, it sends `end_point` for a point-to-point route. Distance and Destination were separate modes at first, but they needed the same inputs except the optional destination, so they were merged.
- **Free run:** The runner's trail (one point every ≥ 3 m) is uploaded as `path` when the run ends. The server simplifies it with Douglas–Peucker (5 m tolerance). For privacy, it trims 200 m from each end when the path is at least 1 km long. It then saves the trail as a route with `source="free"`. During a free run, a "return route" button builds a route back to the start.
- **Off-route detection:** The runner's position is matched to the route within a window of 250 m ahead and 25 m behind the last matched point. The runner is off-route after staying more than 40 m from the route for 4 s, and back on route within 25 m. While off-route, or when the window has no match, the whole route is searched, so the runner can rejoin anywhere. Each off-route event and its duration are counted (not while paused), shown in a warning banner, and saved with the run.
- **GPS accuracy:** The thresholds widen with the accuracy that the device reports: off-route at more than max(40 m, 1.5 × accuracy), and back on route within max(25 m, accuracy). Fixes less accurate than 60 m do not change the off-route state.
- **Route display:** Arrows on the route show the direction to run, and the completed part of the route is drawn in a lighter color.
- **Auto-pause:** The run pauses when the speed stays at or below 0.5 km/h for 2 s and resumes when it stays at or above 1.0 km/h for 2 s. If the device gives no speed, it is estimated from fixes with accuracy within 20 m (capped at 12 m/s). Steps are ignored while paused.
- **Navigation camera:** Zoom 18.5, tilt 45°, rotated to the runner's heading.
- **Leaving the run screen:** The X button on the map and the system back button leave the run screen without stopping the run. Pause/Resume pauses the run, and End (with a confirmation) ends it and opens the run report.
  - Route progress, off-route tracking, and route and uphill voice cues run in `RunViewModel`, which collects the tracking service's metrics directly. They keep updating while another screen is open, and progress continues where it was when the run screen opens again.
  - While a run is active, a "Running: distance, time" bar is shown above the bottom navigation. Tapping it, the center Run tab, or the run notification opens the run screen. The notification reopens the existing app instance (`SINGLE_TOP | CLEAR_TOP`).
  - Starting another run while one is active keeps the current run and shows "A run is already in progress."

#### 10. Rule-Based Pace Alerts and Voice Guidance (Iteration 4; extended in Iteration 5)

Rule-based pace alerts, route and turn guidance, uphill warnings, finish cues, and kilometer summaries are computed locally and spoken with Android `TextToSpeech`; these functions do not call the LLM. Route and uphill cues are computed in `RunViewModel`, which observes tracking metrics, and remain active when the run screen is closed. Iteration 5 adds a separate asynchronous LLM request after each completed kilometer; see *Key Algorithms §16*. Failure or latency of that request does not stop the run or suppress the ordinary split summary.

- **Pace alerts** (`PaceAlertController`): Only the alerts the runner turned on are used. The current pace comes from the GPS speed.
  - "Too slow": the pace is at least 30 s/km slower than the top of the band, and the runner moves at 3 km/h or faster.
  - "Too fast": the pace is at least 30 s/km faster than the bottom of the band.
  - The condition must last 10 s. Each alert plays at most once per pace section. Outside the planned sections, every kilometer counts as a new section. Nothing is checked while paused or below 0.5 m/s.
- **Route cues** (`RouteVoiceGuide`), each spoken once:
  - Start of the run; leaving the route and rejoining it.
  - A turn 100 m ahead (rounded to 10 m) and again within 20 m. Bends of 50° or more are turns; bends of 150° or more are U-turns, which also get a visual prompt.
  - Arrival within 15 m of the end.
- **Uphill cue** (`UphillVoiceGuide`): once, when the start of an uphill section is within 200 m.
- **Kilometer summary** (`RunSplitTracker`): at each whole kilometer, the distance, the elapsed time, and the average pace.
- **Free runs:** The pace maker settings from route input also apply to free runs, so pace alerts work without a route plan. Route cues are not used.

#### 11. Route Recommendation (Iteration 4)

The `recommended` sort scores each shared route as a weighted average of the factors that can be computed:

| Factor | Weight | Value (0–1) |
|---|---|---|
| Rating | 0.35 | (Bayesian average − 1) / 4, with a prior of 3.5 stars worth 3 reviews |
| Popularity | 0.20 | log(1 + p) / log(1 + max p), where p = runs in the last 30 days + 2 × reviews |
| Nearby | 0.25 | exp(−d / 3 km), where d is the distance from the user's location, or from the average start of their past runs |
| Fit | 0.20 | Gaussian of the route length around the user's preferred distance (spread at least 1.5 km) |

- The preferred distance comes from routes the user ran or reviewed. Each route counts with weight max(0, rating − 2), or 1 if unrated, so runs rated 1–2 stars are ignored.
- The score is multiplied by 0.85 for routes the user has already run and by 0.7 for routes the user shared.
- The reason shown to the user comes from the factor that contributed the most.
- The `popular` sort orders by runs in the last 30 days + 2 × reviews, then total runs, then share date.

#### 12. Weather Briefing (Iteration 4)

- The server calls the Open-Meteo forecast and air-quality APIs in parallel (6 s timeout). If only air quality fails, the weather part is still returned. Results are cached for 10 minutes on a 0.05° grid.
- **Rain chance:** The highest hourly precipitation probability in the next 6 hours.
- **Fine-dust grade:** The worse of the PM10 and PM2.5 grades:

  | Grade | PM10 (µg/m³) | PM2.5 (µg/m³) |
  |---|---|---|
  | Good | ≤ 30 | ≤ 15 |
  | Moderate | ≤ 80 | ≤ 35 |
  | Bad | ≤ 150 | ≤ 75 |
  | Very bad | above | above |

- **Running tip:** The first rule that matches:
  1. Thunder.
  2. Rain or snow, or a rain chance of at least 60%.
  3. Feels-like temperature of 30 °C or more.
  4. Feels-like temperature of 0 °C or less.
  5. Wind of 8 m/s or more.
  6. Otherwise: good running weather.
- **App caching:** The app keeps the last briefing for up to 3 hours and shows it immediately on launch. It skips a refresh if the last one was under 10 minutes ago and within 0.02°. If no location is available, it uses central Seoul.

#### 13. Challenges and Quests (Iteration 4)

- **Goals:** Weekly and monthly distance goals. Weeks start on Sunday, and the user's time zone is used.
- **Streak:** Consecutive days with at least one run. The current streak resets if the last run was more than one day ago.
- **Personal bests:** Longest run, fastest average pace (runs of at least 1 km), fastest 1 km split, fastest 5 consecutive splits (5 km), and best week. Each has a value and a date.
- **Lifetime quests (24):** Each shows its progress, target, and the date it was first reached.
  - Run count: 1, 10, 50, 100 runs.
  - Total distance: 10, 50, 100, 300 km.
  - Single run: 5 km, 10 km, half marathon.
  - Daily streak: 3, 7, 30 days.
  - Weekly streak: 4, 12 weeks.
  - Time of day: early bird (finished before 7:00), night owl (finished at 21:00 or later).
  - Group runs: 1, 5.
  - Other: one free run, 5 different routes, one shared route, weekly goal met once.

#### 14. Notifications (Iteration 4)

- **Types:** `follow`, `group_invite`, `group_join` (to the host), `group_message` (to the other members), `post_like`, `post_comment`, and `route_review`. No notification is created for actions on your own content.
- **Delivery:** Every notification is saved for the in-app list. A push is sent only if the recipient has that type turned on. Pushes use FCM HTTP v1 with a service account (`FIREBASE_CREDENTIALS`). They are sent in a background thread after the database transaction commits, as data-only, high-priority messages.
- **Device tokens:** Push text uses the language stored with each device token. Tokens that FCM reports as unregistered are deleted.

#### 15. Telemetry (Iteration 4)

- **Consent:** Telemetry is off until the user allows it. The app asks once, the first time the route screen opens ("Allow" / "Not now"), and Settings has a switch to change the choice. Turning it off deletes unsent events.
- **What is sent:** Only the event type, outcome, operation time, a coarse failure category, and the app version. Events have no account or device ID. GPS and route coordinates, place names, search text, written plans, credentials, and crash messages or stack traces are never sent.
- **Events:** Route generation, place search, authentication, pace plans, run sessions (started, completed, or failed), run reports, and uncaught app crashes. ANRs and native crashes are not captured.
- **Queue:** Events are stored in a local queue (at most 200, oldest dropped first) and uploaded in batches of 25, so events created offline are sent later.
- **Server:** The endpoint validates every field, rejects unknown keys, limits the body to 16 KB, and allows 20 requests per minute. Events are stored without a user even if the request has a login token.
- **Dashboard:** A staff-only page shows success rates, failure categories, average latency, and crash counts by app version. Run completion is shown as a ratio for diagnosis, not as a target. Authentication has no target, because rejected passwords are expected.
- **Retention:** Events older than 90 days are deleted with `purge_telemetry_events`, which should be scheduled on the server.

---

#### 16. Live Run AI Coaching (Iteration 5)

- **Trigger:** `RunViewModel.onMetrics` first calls the normal rule-based announcement handler and then checks for a completed kilometer. `lastCoachedKilometer` prevents duplicate requests for the same split. The request uses split timestamps already produced by `RunSplitTracker`; consecutive cumulative times are converted into individual kilometer paces.
- **Context assembly:** The ViewModel selects the pace section containing the next kilometer boundary, falling back to the overall plan pace range. It selects up to five planned uphill sections within 2 km of the next section and sends their distance ahead and length. Free runs can request advice without a pace plan; in that case the prompt is instructed to use the split trend only.
- **Asynchronous execution:** The request runs in `viewModelScope`, behind a `Mutex` so coaching calls are serialized. Jobs are cancelled when the run session ends or changes, and a session identifier prevents a late response from speaking during a later run. The GPS tracking and ordinary voice cues do not wait for the LLM.
- **Backend validation and prompt:** `validate_live_coach_request` checks types, ranges, at most 60 completed kilometers, at most 12 plan pace segments, and at most five hill summaries. It constructs a reduced context instead of forwarding arbitrary JSON. `build_live_coach_prompt` asks Gemini for one or two short sentences in the app language, grounded only in supplied facts, with practical advice for the next kilometer. It explicitly prohibits invented targets, distances, hills, or claims about how the runner feels, and avoids telling the runner to sprint or run through pain.
- **Provider and limits:** The backend uses the shared Gemini adapter in `api/route_algorithm/llm.py`, with `GEMINI_MODEL` or default `gemini-3.1-flash-lite`, an 8-second timeout, and no retry for this live endpoint. The server limits requests to 12 per minute. The response cleaner strips formatting and keeps at most two sentences; invalid or empty output becomes an LLM error and a **503** response.
- **Speech and failure behavior:** The regular kilometer distance/time/pace summary is spoken by the foreground tracking service. The AI response is appended to the same on-device TextToSpeech queue when it arrives. If the request fails, is invalid, is cancelled, or arrives after the run ends, the app omits that coaching cue; tracking and the regular summary continue.
- **Data boundary:** The live endpoint receives pace and plan facts, not GPS coordinates, route geometry, account identifiers, or the original natural-language goal. The endpoint does not save the context or response to the database. This live coaching call is not currently a separate telemetry event.

```mermaid
flowchart TB
    Metrics["RunTrackingService: metrics and split times"] --> VM["RunViewModel: detect kilometer and assemble context"]
    VM --> Repo["CoachRepository / Retrofit ApiService"]
    Repo --> View["Django coach view: validate request and rate limit"]
    View --> Service["live_run_coach service: prompt and response validation"]
    Service --> Gemini["Gemini API"]
    Gemini --> Service
    Service --> Repo
    Repo --> VM
    VM --> TTS["TextToSpeech queue: speak AI cue after response"]
    Metrics --> TTS0["Foreground service: ordinary split summary"]
```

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

#### Final Navigation (Iteration 5)

After login, the app opens on a five-tab bottom bar:

```text
[ Calendar ]  [ Community ]  ( Run )  [ Challenge ]  [ My Page ]
     │              │           │            │             │
     │              │           │            │             ├─ Profile card (follow counts), Running style
     │              │           │            │             ├─ Saved routes / Run history (Run again)
     │              │           │            │             ├─ Group invites
     │              │           │            │             └─ Settings (theme, language, push notifications,
     │              │           │            │                          usage telemetry, log out, account deletion)
     │              │           │            └─ 🔔, Goals, Streak, Personal bests, Quest checklist
     │              │           └─ RouteInput (Free / Route with optional destination; pace maker: pace range,
     │              │                 slow/fast alerts, goal text → RunPlanCard with editable pace sections)
     │              │                 → RouteResult → RunNavigation (voice guidance, off-route banner, auto-pause,
     │              │                   Pause / End, X to leave)
     │              │                 → RunReport (pace chart with target band, splits, coach comment, rating, next run)
     │              └─ 🔔, Shared routes (Recommended / Latest / Popular / Rating / Reviews, Following filter),
     │                 Groups (private, invites), Board → UserProfile (follow)
     └─ 🔔, Weather & fine-dust cards, monthly distance calendar, joined group runs
```

- The Run tab is a round lime button in the center of the bar. It has a green glow when it is selected. While a run is active, it opens the run screen instead of route input.
- While a run is active and another screen is open, a "Running" bar above the bottom bar shows the distance and time and opens the run screen.
- Calendar days are shaded by distance in four levels: under 5 km, 5–10 km, 10–20 km, and 20 km or more.
- Tapping a push notification opens the related post, group, shared route, or profile.
- 🔔 is the notification bell. It sits on the right of the Calendar, Community, and Challenge titles, shows the unread count, and opens Notifications. It is hidden when logged out, and the unread count is refreshed whenever one of these tabs opens.
- The telemetry consent dialog appears once, the first time the Run tab's route input opens.
- My Page's top bar has only the Settings button. Theme, language, and log out are in Settings. The log-in screens and the guest My Page cannot open Settings, so they keep their own theme and language buttons.

The Iteration 3 UI is no longer limited to route generation. It now includes a community tab, route sharing and reviews, group discovery and chat, board posts with moderation, saved-route management, and profile-based route and run history. The app is designed as a full route-planning + training-social flow centered around the route result screen and the My Page/community tab.

---

#### Live Coaching Interaction During a Run

At each whole-kilometer milestone, the tracking service publishes the elapsed split. `RunViewModel` speaks the existing kilometer summary through the foreground service and independently starts a coaching request. When the backend reply arrives, the app adds it to the TextToSpeech queue. Location updates, route progress, pause/resume, off-route detection, and navigation cues continue while the request is in flight.

```mermaid
sequenceDiagram
    participant Tracking as Tracking service
    participant VM as RunViewModel
    participant AndroidData as CoachRepository / ApiService
    participant Backend as Django coach service and Gemini
    participant TTS as On-device TextToSpeech
    Tracking->>VM: Metrics and completed split times
    Tracking->>TTS: Speak regular kilometer summary
    VM->>VM: Detect new whole-km split and assemble context
    VM->>AndroidData: LiveRunCoachRequest with pace/plan/hill facts
    AndroidData->>Backend: POST /api/v1/runs/live-coaching/
    Backend->>Backend: Validate and build a language-specific prompt
    Backend-->>AndroidData: Success envelope with short coaching message
    AndroidData-->>VM: Coaching message
    VM->>TTS: Append the AI cue to the speech queue
```

## 4. Design Patterns

The patterns below are present in the final Android and Django implementation. “Service Layer” is an architectural pattern, and MVVM is an application architecture pattern; both are included because the course guideline explicitly accepts architectural patterns such as client-server and MVVM. The Repository Pattern is also used on Android. Pattern names are used only where the code has the corresponding structure; provider selection is not described as Strategy because the current LLM adapter has one concrete Gemini implementation.

### 4.1 MVVM-Style Presentation Pattern (Android)

- **Implementation:** `android_app/app/src/main/java/com/example/runtime/ui/route/RunViewModel.kt`, `RouteViewModel.kt`, and Compose screens such as `RunNavigationScreen.kt` and `RouteInputScreen.kt`.
- **Problem:** Route planning and an active run involve asynchronous calls, GPS-derived state, pace targets, and navigation cues. Keeping those transitions inside composable functions would couple rendering to business operations and make state transitions harder to test.
- **Why this pattern:** The team keeps screen-facing state and orchestration in Android `ViewModel` classes while Compose renders the current state. This fits the lifecycle of screens and coroutine-based work better than making composables own long-running tasks or directly call Retrofit.
- **Key roles:**
  - **View:** Compose screens render the route/run state and forward user actions.
  - **ViewModel:** `RouteViewModel` and `RunViewModel` own screen state and coordinate repositories, tracking metrics, and coaching events.
  - **Data/model components:** DTOs represent API data; repositories access API operations; `RunTrackingService` publishes sensor and run metrics.
- **Benefit:** UI rendering is separated from request orchestration, and ViewModel behavior can be exercised with fake API implementations and unit tests. During live coaching, `RunViewModel` detects a new split and starts an asynchronous request without blocking GPS tracking.
- **Core code (`RunViewModel.kt`):**

```kotlin
var routeProgress by mutableStateOf(RouteProgress(0.0, Double.POSITIVE_INFINITY, 0.0))
    private set

if (target != null && result == null) {
    announce(metrics)
    requestKilometerCoaching(metrics)
}
```

### 4.2 Repository Pattern (Android Data Access)

- **Implementation:** `android_app/app/src/main/java/com/example/runtime/data/repository/CoachRepository.kt`; related examples include `RouteRepository.kt` and `CommunityRepository.kt`.
- **Problem:** ViewModels need to use several HTTP endpoints and handle the common response envelope. Calling Retrofit methods directly throughout the UI layer would spread request construction and response-unwrapping logic across screens.
- **Why this pattern:** A repository provides a feature-oriented API to ViewModels while hiding the Retrofit interface and response handling. It was chosen over direct calls from Compose/ViewModels to keep the UI independent of endpoint details. The repository accepts `ApiService` in its constructor, so tests can supply a fake implementation without a live server.
- **Key roles:**
  - **Client:** `RunViewModel` / `RouteViewModel` request a domain operation.
  - **Repository:** `CoachRepository` exposes operations such as `liveRunCoaching` and `planRun`.
  - **Remote data source:** `ApiService` declares Retrofit endpoints; `ApiClient` configures Retrofit, authentication, language, and logging interceptors.
  - **Data contracts:** `LiveRunCoachRequest` and `LiveRunCoachResponse` in `Dto.kt` serialize the API payload.
- **Benefit:** Networking concerns are centralized per feature, ViewModels do not depend on raw HTTP details, and repository tests can inject `FakeApiService`.
- **Core code (`CoachRepository.kt`):**

```kotlin
class CoachRepository(private val api: ApiService = ApiClient.api) {
    suspend fun liveRunCoaching(request: LiveRunCoachRequest): LiveRunCoachResponse =
        api.liveRunCoaching(request).requireData()
}
```

### 4.3 Backend Service Layer Pattern

- **Implementation:** `backend/api/views/coach.py`, `backend/api/services/live_run_coach.py`, and the shared provider adapter in `backend/api/route_algorithm/llm.py`.
- **Problem:** The live endpoint must validate a client request, construct a prompt from trusted numeric facts, call an external model, constrain spoken output, and map failures to an HTTP response. Putting all of this in the Django view would mix HTTP concerns with coaching and provider logic; implementing the model call in Android would expose credentials and duplicate prompt rules.
- **Why this pattern:** The Django view handles the HTTP boundary and rate limit, while the service owns domain validation, context reduction, prompting, and output cleanup. The shared LLM adapter owns provider transport and configuration. This keeps API-specific and AI-specific responsibilities separate.
- **Key roles:**
  - **Controller/view:** `live_run_coaching` validates request shape and maps success or failure to HTTP status/envelope.
  - **Domain service:** `validate_live_coach_request`, `build_live_coach_prompt`, and `generate_live_coaching` enforce limits and create a short response.
  - **Provider adapter:** `generate_text` calls the configured Gemini API using the server-side key.
- **Benefit:** Prompt and validation rules are independently unit-testable; the mobile app does not receive the provider secret; external model errors become a stable `503` API response.
- **Core code (`coach.py`):**

```python
context, error = validate_live_coach_request(request.data)
if error:
    return _error(error, status.HTTP_400_BAD_REQUEST)
try:
    message = generate_live_coaching(context, request_language(request))
except LLMError:
    return _error("Live coaching is temporarily unavailable.", status.HTTP_503_SERVICE_UNAVAILABLE)
```

### 4.4 Reactive State Observation

Run data is published from `RunTrackingService` using `StateFlow` (`metrics`, `trail`, and `splitTimes`). Compose screens collect those flows with `collectAsState()`, so a new sensor or split update causes the relevant UI to recompose. This is the observer-style part of the Android state flow; it is not a separate hand-written Observer hierarchy.

### 4.5 Patterns Considered but Not Claimed

- The current Gemini adapter is a shared provider utility, but the source does not define interchangeable provider implementations behind a common interface. Therefore it is not documented as the Strategy Pattern.
- The Django ORM is used directly by service/view modules; no independent repository abstraction is claimed for backend database access.
- Testing plans and test results belong in the separate Testing Documentation, not in this design-pattern section.

