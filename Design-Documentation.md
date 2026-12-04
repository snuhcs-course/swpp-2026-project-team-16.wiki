# Design Documentation

## 1. Document Revision History

| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v0.1.0 | 2026-09-29 | Initial system architecture and API design | SoonYoung Park |
| v0.1.1 | 2026-10-06 | Updated the backend stack to Django, routing integration, and UI architecture | SoonYoung Park |
| v0.1.2 | 2026-10-07 | Added the JSON API specification | Anton |
| v0.1.3 | 2026-10-09 | Refined screen flow, Gemini briefing specification, and Iteration 1 prototype findings | SoonYoung Park |
| v0.2.0 | 2026-10-21 | Added local street data, elevation, route scoring, authentication, and route APIs | Yewon Lee |
| v0.2.1 | 2026-10-21 | Added the system architecture diagram | Anton |
| v0.2.2 | 2026-10-23 | Added slope color rules and ground-truth findings for crossings and elevation | Yewon Lee |
| v0.3.0 | 2026-11-06 | Added run tracking, route sharing, groups, reviews, and community features | Anton |
| v0.3.1 | 2026-11-18 | Added field-testing design updates for GPS fusion, elevation cases, localized place names, and route actions | Yewon Lee |
| v0.4.0 | 2026-11-18 | Added run coaching, voice guidance, auto-pause, social workflows, notifications, and Render deployment | Yewon Lee |
| v0.4.1 | 2026-11-18 | Updated Google sign-in to create new accounts | Yewon Lee |
| v0.4.2 | 2026-11-18 | Combined route distance and destination flows into a route mode with an optional destination | Yewon Lee |
| v0.4.3 | 2026-11-18 | Kept runs active when the run screen closes and added the Running bar | Yewon Lee |
| v0.4.4 | 2026-11-18 | Moved theme, language, and logout controls into Settings and repositioned notification controls | Yewon Lee |
| v0.5.0 | 2026-11-20 | Documented pace maker, telemetry, bilingual search, and run-screen behavior | Yewon Lee |
| v0.5.1 | 2026-11-20 | Moved route and hill voice cue ownership into `RunViewModel` | Yewon Lee |
| v0.6.0 | 2026-11-24 | Added live kilometer coaching and design-pattern analysis | SoonYoung Park |
| v0.6.1 | 2026-12-03 | Updated TMAP pedestrian routing, route variation, run recovery, route links, and ANR/live-coaching telemetry | Soonyoung Park |

---

## 2. System Design

### 2.1 System Architecture

RunTime is an Android client backed by a Django REST API. The Android app owns screen interaction, location and motion tracking, route matching, voice playback, and local recovery. The backend owns route requests, AI calls, persistent user and community data, report generation, and telemetry aggregation.

```mermaid
flowchart TB
    Android["Android app\nJetpack Compose, Naver Map, GPS/IMU"]
    Django["Django REST API\nvalidation, domain services, auth"]
    DB[("PostgreSQL on Render\nSQLite for local development")]
    TMAP["TMAP APIs\nPedestrian routing, POI, reverse geocoding"]
    Gemini["Google Gemini\nBriefing, pace plan, report, live coaching"]
    Places["Google Places API\nEnglish place search"]
    External["Open-Meteo / Open-Elevation\nElevation and weather"]
    Firebase["Firebase Cloud Messaging"]
    Android <-->|"HTTPS REST / token auth"| Django
    Django <--> DB
    Django --> TMAP
    Django --> Gemini
    Django --> Places
    Django --> External
    Django --> Firebase
    Firebase -->|"push notifications"| Android
```

The Android app uses the Naver Maps SDK for map rendering. A foreground service collects location and motion updates during a run. The backend sends push messages through Firebase Cloud Messaging (FCM). API keys for TMAP, Google services, and Gemini are configured on the backend; the Android app does not call Gemini directly.

#### Architectural Rationale

- **Client-server:** Provider credentials, account data, shared content, route analysis, and AI prompts remain on the backend. The Android client remains responsible for immediate location feedback and voice interaction.
- **REST:** Route, profile, community, and run workflows use discrete request-response operations. Long-lived GPS updates remain on-device instead of being streamed to the backend.
- **Django and relational persistence:** Django REST Framework and the ORM provide authentication, validation, relational records, and staff access to aggregate telemetry.
- **TMAP pedestrian routing:** The current route-generation path calls TMAP's pedestrian route API through ordered waypoints. The earlier design text described OSMnx/NetworkX shortest-path routing as the active router; that is not what the supplied current `algorithm.py` uses.
- **AI boundary:** Gemini calls run from Django through `api/route_algorithm/llm.py`; this keeps the API key and prompt construction off-device and lets server-side validators constrain inputs and outputs.
- **Local-first running:** GPS tracking, route progress, and rule-based voice guidance continue while a live AI request is in flight or unavailable. Run snapshots and pending run uploads are stored locally to support recovery.
- **Render deployment:** Render hosts the Django service and PostgreSQL database. Runtime secrets and provider keys are environment variables. The current route path depends on the configured TMAP pedestrian API key; local `street_graph.py` utilities are not used to find the route in the current `algorithm.py` path.

### 2.2 Module Responsibilities

| Layer | Main responsibilities | Representative files |
| :--- | :--- | :--- |
| Compose UI | Route input/result, run navigation/report, calendar, community, groups, profile, settings | `ui/route/*Screen.kt`, `ui/community/*`, `MainActivity.kt` |
| ViewModels | UI state, user actions, repository calls, live run orchestration | `RouteViewModel.kt`, `RunViewModel.kt`, `CommunityViewModel.kt` |
| Android data | Retrofit API, DTOs, repositories, auth token, telemetry, run recovery | `data/remote/ApiService.kt`, `data/repository/*`, `data/run/*`, `data/telemetry/Telemetry.kt` |
| Tracking service | Foreground location/motion collection, metrics and split flows, TTS announcements | `data/run/RunTrackingService.kt` |
| Django API | URL routing, authentication, request validation, throttling, response envelopes | `backend/urls.py`, `api/views/*` |
| Backend services | Route algorithm, AI prompts, integrations, notifications, reporting, telemetry | `api/route_algorithm/*`, `api/services/*` |
| Persistence | Accounts, routes, runs, social entities, notifications, telemetry | `api/models.py`, `api/migrations/*` |

### 2.3 Design Evolution and Current Decisions

- **Route provider change:** Earlier versions built paths on OSM walking graphs. The supplied current route algorithm requests pedestrian geometry from TMAP. It still generates waypoint layouts and scores returned candidates in the backend.
- **Route variation:** `POST /api/v1/routes/generate/` accepts `variation` from 0 through 7. The Android app advances this value when the user requests another set. The backend offsets waypoint angles for loop, out-and-back, and point-to-point candidate shapes.
- **Route overlap limitation:** The current `algorithm.py` deduplicates identical candidate geometries and ranks candidates by distance fit, elevation, crossings, and preferences. It contains no explicit road-segment reuse penalty. Routes can still overlap or require a U-turn. This is a limitation of the supplied source and should not be documented as an implemented guarantee.
- **Distance guard:** Route requests below 500 m are rejected by the Django endpoint; the Android input flow also enforces a 0.5 km minimum.
- **Run recovery:** `RunViewModel` writes periodic active-run snapshots through `RunSnapshotStore`; completed run uploads that fail are retained in `PendingRunQueue` and retried when the device is online and the matching user is active.
- **Live coaching isolation:** A completed kilometer triggers an asynchronous coaching request. The regular split announcement and tracking do not wait for Gemini, and late responses are ignored after the run session changes or ends.
- **Link sharing:** `RouteLink` stores a token associated with a route. The backend serves a web landing page and Android App Links metadata; the page can open RunTime or show the route in Google Maps.

---

## 3. Design Details

### 3.1 API Design

The Android client uses Retrofit with Kotlin serialization. Most Django endpoints return JSON envelopes with `status` and `data`; errors return `status` and `message`. Authentication uses Django REST Framework tokens where an account is required. Some read-only community and route-link endpoints are public.

| Endpoint | Purpose | Important contract |
| :--- | :--- | :--- |
| `POST /api/v1/routes/generate/` | Generate route candidates and briefings | GeoJSON start point, optional end point, distance in meters (minimum 500), language, preferences, optional preference text, and `variation` 0–7; returns up to three options |
| `GET /api/v1/places/search/` | Search for places | `q` and language; Korean uses TMAP POI and English uses Google Places |
| `POST /api/v1/runs/plan/` | Create a pace plan | Goal text, total distance, optional pace range, and alert choices; returns plan fields and pace sections |
| `POST /api/v1/runs/live-coaching/` | Request coaching after a kilometer split | Completed km, distance, elapsed seconds, split paces, optional plan/next target, and upcoming hills; returns a short message |
| `POST /api/v1/runs/` | Save a completed run | Route reference, distance, duration, plan, splits, off-route summary, optional path/group and client id |
| `GET /api/v1/runs/{id}/report/` | Retrieve a run report | Authenticated, owner-scoped report with split comparison and coaching output |
| `POST /api/v1/routes/links/` | Create or retrieve a route link | Route reference; returns a shareable link |
| `/api/v1/community/*`, `/api/v1/groups/*`, `/api/v1/board/*` | Social workflows | Route sharing/reviews, groups and membership, invites/chat, posts/comments and moderation actions |
| `/api/v1/telemetry/events/` | Upload anonymous telemetry | Allow-listed event batches; no user or device identifier accepted |
| `/telemetry/dashboard/` | View aggregate telemetry | Django web session with `is_staff=True` required |

#### Route Generation Request

```json
{
  "starting_point": {
    "type": "Point",
    "coordinates": [126.9784, 37.5665]
  },
  "end_point": null,
  "distance": 2500,
  "language": "ko",
  "preferences": ["few_signals"],
  "preference_text": "언덕이 적은 길",
  "variation": 0
}
```

`distance` is an integer number of meters. Requests below 500 m or with an invalid `variation` are rejected with HTTP 400. Route-provider or map-data failures return an unavailable response; the endpoint uses a 60-second route-generation wait limit.

#### Live Coaching Request

```json
{
  "completed_km": 3,
  "distance_m": 3020,
  "elapsed_s": 1110,
  "split_paces_s": [375, 380, 390],
  "plan": null,
  "next_target_pace_min_s": 360,
  "next_target_pace_max_s": 390,
  "upcoming_hills": [{"distance_ahead_m": 180, "length_m": 350}]
}
```

The backend validates field types and bounds, reduces the request to approved numeric facts, and builds a language-specific prompt. The live coaching LLM request has a 10-second timeout and no retry; the endpoint is throttled at 12 requests per minute. AI failure returns HTTP 503, allowing the app to omit the AI cue while preserving the normal kilometer announcement.

### 3.2 Data Model

The main relational records are Django models. Telemetry is intentionally not related to `User`, a device, or a session.

```mermaid
erDiagram
    USER ||--o{ ROUTE : creates
    ROUTE ||--o{ TEMPORARY_ROUTE : materialized_from
    USER ||--o{ USER_SAVED_ROUTE : saves
    ROUTE ||--o{ USER_SAVED_ROUTE : appears_in
    USER ||--o{ ROUTE_RUN : completes
    ROUTE ||--o{ ROUTE_RUN : records
    ROUTE ||--o| SHARED_ROUTE : shared_as
    SHARED_ROUTE ||--o{ ROUTE_REVIEW : receives
    USER ||--o{ ROUTE_REVIEW : writes
    ROUTE ||--o{ RUNNING_GROUP : used_by
    RUNNING_GROUP ||--o{ GROUP_MEMBER : has
    USER ||--o{ GROUP_MEMBER : joins
    USER ||--o{ NOTIFICATION : receives
    TELEMETRY_EVENT }o..o{ USER : "no identity relationship"
```

- **Route lifecycle:** `TemporaryRoute` holds generated candidates. Saving or recording a run creates/reuses a persistent `Route`. `UserSavedRoute` links a user to a route and stores the user's display name.
- **Run record:** `RouteRun` stores owner, route, distance, duration, optional plan, split times, off-route counters, report, rating, and an idempotency `client_id`. Run geometry belongs to the related `Route`; a submitted free-run path is used to create that route.
- **Social entities:** `SharedRoute` associates a route with its sharer; `RouteReview` stores a rating/comment. Groups have a host, route, meeting details, membership, optional private access, invites, and messages. Board posts/comments have related moderation and interaction records.
- **Profile and notifications:** `Profile` stores user-facing running/social settings. `Notification` and `DeviceToken` support in-app and FCM delivery.
- **Telemetry:** `TelemetryEvent` stores event name, outcome, optional duration/failure category, app version, and server receive time. It has no user, account, device, location, or free-text field.
- **Database:** PostgreSQL is used on Render; SQLite is used for local development and tests.

### 3.3 Key Algorithms and Components

#### Route candidate construction and ranking

`api/route_algorithm/algorithm.py` converts start/end coordinates to a local metric frame and builds waypoint layouts:

- **Loop:** Four ordered waypoints are placed around the start using four base rotations.
- **Out-and-back:** A turnaround point is selected from eight base directions.
- **Point-to-point:** When the direct route is shorter than the requested distance, waypoint candidates are placed on ellipses with the start and end as foci. If the pedestrian shortest route already meets or exceeds the requested distance, that route may be returned and marked as shortest-path behavior.
- **Provider routing:** Each candidate is requested through TMAP Pedestrian API with ordered `passList` coordinates. TMAP supports up to five pass-list points; the current loop layout uses four.
- **Distance refinement:** The generator estimates candidate size, requests candidates, and refines up to three candidates that are furthest from the target. It removes identical geometries and limits scored candidates.
- **Features and ranking:** It counts signalized crossings from the Seoul crossing dataset, fetches/caches elevation from Open-Meteo, estimates uphill sections, and applies route preference weights. It returns up to three ranked routes with elevation and briefing data.
- **Regeneration:** The app increments `variation`; the backend adds a small angle offset to the base waypoint shapes. This increases the chance of getting a different candidate set but does not guarantee distinct or non-overlapping streets.
- **Current limitation:** The supplied active route algorithm does not include an explicit reused-road penalty. `street_graph.py` and its graph-building command remain in the repository, but the current `algorithm.py` path uses TMAP route geometry rather than graph shortest paths.

#### Place search

`api/services/tmap.py` wraps TMAP POI search, reverse geocoding, and pedestrian routing. English search is routed through `api/services/google_places.py`; provider selection occurs in `api/views/places.py`. Provider keys and HTTP calls remain on the server.

#### Pace plan, briefing, and post-run report

- `api/services/run_coach.py` builds a prompt from the runner's goal, selected distance and pace range, running-style context, and language. It validates the returned plan and pace sections before sending them to the client. On provider failure, the service returns a rule-based plan/comment/recommendation where supported.
- `api/route_algorithm/briefing.py` builds a route briefing from generated route facts, including distance, elevation, signalized crossings, and uphill sections. A template fallback is available when the AI provider fails.
- Run reports calculate split pace and target-band comparisons from saved run data. The AI writes a short comment and next-run recommendation from these prepared facts; the report is stored with the run.

#### Run tracking, route progress, and voice

- `RunTrackingService` runs as an Android foreground service and publishes `StateFlow` updates for metrics, trail, and splits.
- `RunFusion` combines GPS and motion signals. `RunAutoPauseController` applies the stop/resume thresholds. Route matching and off-route detection continue outside the visible run screen through `RunViewModel` and the service.
- `PaceAlertController` checks selected pace alerts locally. Route turns, U-turns, hills, off-route/rejoin events, finish, and kilometer summaries are spoken with Android TextToSpeech. These rule-based cues do not require an LLM request.
- At whole-kilometer milestones, the ordinary split summary is spoken immediately. The AI cue is requested asynchronously and appended if a timely valid response arrives.

#### Persistent run recovery and upload

- `RunSnapshotStore` periodically writes an active-run snapshot to an `AtomicFile`-backed JSON file. On app start, an eligible interrupted run can be restored.
- `PendingRunQueue` stores completed run upload requests in a local JSON file. `PendingRunUploader` retries when connectivity returns and the same account is active. A client-generated ID makes the server-side run record idempotent.
- This queue is for completed run uploads; it is not a general offline mode for map, AI, or community features.

#### Telemetry and crash health

- The Android app asks once for telemetry consent when route input is first opened. Consent defaults to off and can be changed in Settings; disabling it clears unsent events.
- Android queues up to 200 events locally and uploads batches of up to 25. Events cover route generation, place search, authentication, pace plan, run session, run report, live coaching, app session, app crash, and supported ANR signals.
- The backend accepts only enumerated fields, limits request size and rate, and stores no user/device identifier. The staff dashboard reports aggregate counts, outcomes, durations, coarse failure categories, app-version crash/ANR counts, and ANR rate.
- Uncaught Android application exceptions create a generic crash event without exception text or stack trace. Android historical ANRs are checked on a later launch on supported OS versions. Native crashes are not captured by this custom handler. Telemetry remains consent-dependent.
- `purge_telemetry_events` supports the 90-day retention policy; the command must be scheduled in the deployed environment.

### 3.4 Client UI Architecture

The app uses five bottom tabs: Calendar, Community, Run, Challenge, and My Page. The center Run tab opens either Free Run/route input or the active run. When a run is active while another screen is shown, a Running bar returns the user to the run screen.

```mermaid
flowchart TD
    Tabs["Calendar / Community / Run / Challenge / My Page"] --> RouteInput["Free run or route input"]
    RouteInput --> RouteResult["Candidate routes and briefing"]
    RouteResult --> RunScreen["Foreground run tracking"]
    RunScreen --> Report["Run report"]
    RouteResult --> Saved["Save, share, or run"]
    Tabs --> Social["Community, groups, profiles, board"]
    Tabs --> Daily["Weather, calendar, goals, challenges"]
    Tabs --> Settings["Language, theme, notifications, telemetry, account"]
```

- **Route input/result:** Supports Free Run and route planning, place search, distance validation, optional pace guide, route preferences, candidate selection, route regeneration, elevation and briefing, save/share, and run start.
- **Run screen:** Displays the selected route, route direction, completed portion, runner position, metrics, guidance, pause/resume/end actions, and off-route status. Map overlays are drawn without clipping the underlying Naver map surface, avoiding black rendering artifacts on physical devices.
- **Run report/history:** Shows the chart and splits, coach comment, rating, next-run recommendation, and a report archive from My Page.
- **Community:** Tabs cover shared routes, groups, and posts. Search and refresh actions update the list; share links can be copied/shared outside the app.
- **Settings:** Includes theme and language, notification categories, telemetry consent, logout, and account deletion.
- **Error states:** Route and plan input validation, provider/network failures, missing permissions, unavailable AI, and run-upload failures have separate UI feedback/fallback paths.

---

## 4. Design Patterns

The following patterns are documented only where their structure is present in the supplied source. MVVM and Service Layer are architecture-level patterns; Repository is an Android data-access pattern.

### 4.1 MVVM-style Presentation Pattern — Android

- **Implementation:** `RouteViewModel.kt`, `RunViewModel.kt`, `RunNavigationScreen.kt`, `RouteInputScreen.kt`.
- **Problem:** Route generation and active runs combine asynchronous network requests, GPS state, pace settings, and screen events. Putting these operations in Compose functions would tie side effects to rendering and UI lifecycle.
- **Why this pattern:** ViewModels hold screen-facing state and coordinate repositories/services, while composables render the state and forward actions. This is a better fit for lifecycle-aware, coroutine-driven Android UI than keeping long-running work in composables.
- **Roles:** Compose screen = View; `RouteViewModel`/`RunViewModel` = presentation state and orchestration; repositories and `RunTrackingService` = data and tracking sources.
- **Benefit:** UI and request orchestration are separated; the ViewModel behavior can be tested with fake APIs. Live coaching is launched independently from regular run announcements.
- **Core code (`RunViewModel.kt`):**

```kotlin
if (target != null && result == null) {
    announce(metrics)
    requestKilometerCoaching(metrics)
}
```

### 4.2 Repository Pattern — Android Data Access

- **Implementation:** `data/repository/CoachRepository.kt`, `RouteRepository.kt`, `CommunityRepository.kt`.
- **Problem:** ViewModels need feature-level operations but should not manage Retrofit endpoint details or decode response envelopes.
- **Why this pattern:** Repositories provide operations such as planning a run or requesting live coaching and hide the Retrofit service and response unwrapping. Direct network calls from Compose screens would spread transport concerns across the UI.
- **Roles:** ViewModel = client; `CoachRepository` = repository; `ApiService` = remote data source; DTOs in `Dto.kt` = serialized contract.
- **Benefit:** Endpoint and response changes are localized, and tests can inject a fake `ApiService`.
- **Core code (`CoachRepository.kt`):**

```kotlin
class CoachRepository(private val api: ApiService = ApiClient.api) {
    suspend fun liveRunCoaching(request: LiveRunCoachRequest): LiveRunCoachResponse =
        api.liveRunCoaching(request).requireData()
}
```

### 4.3 Service Layer Pattern — Django Backend

- **Implementation:** `api/views/coach.py`, `api/services/live_run_coach.py`, and `api/route_algorithm/llm.py`.
- **Problem:** A live coaching request needs HTTP validation, rate limiting, context reduction, prompt construction, provider communication, output cleaning, and error mapping.
- **Why this pattern:** The view owns the HTTP boundary and status codes; the service owns coaching rules and prompt/output validation; the LLM adapter owns provider transport. Keeping these responsibilities in one view would make the endpoint harder to test and maintain.
- **Roles:** Django view = request/controller boundary; `live_run_coach` = domain service; `llm.generate_text` = external-provider adapter.
- **Benefit:** Prompt rules can be unit-tested without a network call, API secrets stay on the server, and provider failures map to a stable API error.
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

### 4.4 Reactive State Observation — Android

`RunTrackingService` publishes metrics, route trail, and split data as `StateFlow`. ViewModels and Compose collect the flows and update only the relevant screen state. The implementation uses Kotlin Flow rather than a custom Observer class hierarchy.

### 4.5 Patterns Not Claimed

- **No backend Repository Pattern claim:** Django views/services use the ORM directly; the source does not define an independent database repository abstraction.
- **No Strategy Pattern claim for LLM providers:** The current adapter is configured around Gemini and does not expose multiple interchangeable provider implementations.
- **No road-reuse penalty claim:** The current routing source does not include an explicit route-segment reuse cost. Route regeneration varies waypoint geometry and deduplicates identical candidate paths, but does not guarantee U-turn elimination.

