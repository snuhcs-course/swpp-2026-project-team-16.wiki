# Requirements & Specifications

## 1. Document Revision History

| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v0.1.0 | 2026-09-29 | Initial draft for Iteration 1 | SoonYoung Park |
| v0.1.1 | 2026-09-30 | Updated scope management and functional requirements | SoonYoung Park |
| v0.1.2 | 2026-10-06 | Updated the backend stack, routing approach, and GeoJSON contract | SoonYoung Park |
| v0.1.3 | 2026-10-09 | Added point-to-point routes, POI search, bilingual UI, and latency targets | SoonYoung Park |
| v0.2.0 | 2026-10-21 | Added account management, route options, elevation and signal data, and route naming | Yewon Lee |
| v0.3.0 | 2026-11-06 | Added route sharing, reviews, community board, running groups, GPS run tracking, and profile/community workflows | Anton |
| v0.3.1 | 2026-11-18 | Updated Google sign-in to register new users directly | Yewon Lee |
| v0.4.0 | 2026-11-20 | Aligned requirements with Iteration 4 run coaching, pace maker, voice guidance, free runs, off-route detection, auto-pause, social and daily-use features, telemetry, and Render deployment | Yewon Lee |
| v0.5.0 | 2026-12-03 | Aligned the final iteration with TMAP pedestrian routing, the 0.5 km minimum, route regeneration, live AI coaching, persistent run recovery, link sharing, and ANR/crash telemetry | Soonyoung Park |

---

## 2. Project Abstract

RunTime is an Android running app for runners who want a route and pace plan that fit a workout goal. It creates loop and point-to-point routes by placing waypoints and requesting pedestrian routes from TMAP, then compares candidates by distance, elevation, and signalized crossings. Runners can set an optional pace range and describe interval goals in natural language; the app returns an editable plan and gives rule-based voice guidance while running. Gemini provides a route briefing, per-kilometer coaching, and a post-run comment and next-run recommendation. The app also supports free runs, run history, route sharing, running groups, community features, goals, weather, and notifications. It is deployed as an Android client backed by a Django REST API and PostgreSQL on Render.

---

## 3. Target Customers

- **Urban runners:** Runners seeking pedestrian routes with fewer signalized crossings or steep climbs.
- **Goal-oriented runners:** Runners who want a pace plan, in-run feedback, and a post-run summary for a specific workout.
- **Runners in unfamiliar areas:** Local or international runners who want to search for a place and create a loop or point-to-point course.
- **Social runners:** Runners who share routes, join group runs, follow other runners, and use community features for motivation.

---

## 4. Scope Management

| In Scope | Out of Scope |
| :--- | :--- |
| Generate loop and point-to-point pedestrian routes of at least 0.5 km; regenerate route candidates | iOS and Wear OS applications |
| Search for places in Korean or English; switch the app language between Korean and English | Guarantee that every generated route is safe or accessible in current real-world conditions |
| Create and edit pace plans, including pace sections and optional slow/fast alerts | Automatic route recalculation after the runner leaves the route |
| Track route runs and free runs with location and motion data, background tracking, auto-pause, and route-progress feedback | Fully offline map display and route generation |
| Provide rule-based voice guidance and AI coaching after kilometer splits | Guaranteed unique route geometry or guaranteed elimination of every U-turn |
| Display run reports, pace splits, coach comments, and next-run recommendations | Wearable-device support |
| Save, rename, delete, link-share, and run saved routes again | Monetization and a public route marketplace |
| Support profiles, follows, blocks, groups, invites, chat, route reviews, and community posts | |
| Provide calendar, weather, goals, streaks, personal bests, quests, and notifications | |
| Collect consent-based, privacy-limited telemetry and provide staff-only aggregate reporting | |

---

## 5. Competitive Landscape

The comparison describes the intended product scope; it does not claim that every route will be unique or suitable for every real-world condition.

| Capability | General map apps | Running apps | RunTime |
| :--- | :---: | :---: | :---: |
| Create a loop route from a selected start point | Varies | Often available | Yes |
| Choose a pedestrian route for running | Yes | Varies | Yes, through TMAP pedestrian routing |
| Compare route distance, elevation, and signalized crossings | Limited | Varies | Yes |
| Turn a natural-language workout goal into editable pace sections | No | Limited | Yes |
| Give route, pace, and kilometer voice cues | Partial | Yes | Yes |
| Give a short AI cue grounded in recent splits and the next goal | No | Varies | Yes |
| Combine route sharing with groups and a running community | Partial | Yes | Yes |

---

## 6. Functional Requirements

### 6.1 User Stories

1. **Route planning:** As a runner, I want to generate a loop or point-to-point pedestrian route for a chosen distance, so that I can run a planned course.
2. **Place search:** As a local or international runner, I want to search for places in Korean or English, so that I can choose a start and optional destination.
3. **Pace planning:** As a runner with a workout goal, I want to describe pace intervals and edit the resulting plan, so that I can check that the plan matches my intention before running.
4. **Run tracking:** As a runner, I want the app to track route or free runs and guide me with voice cues, so that I can run without repeatedly looking at my phone.
5. **Live coaching:** As a runner, I want concise advice after each completed kilometer based on my splits and upcoming target, so that I can adjust the next section.
6. **Run review:** As a runner, I want to review splits, a coach comment, and a next-run suggestion, so that I can understand the completed workout.
7. **Route management:** As a runner, I want to save, rename, reopen, and share routes, so that I can reuse routes and send them to others.
8. **Account and profile:** As a runner, I want to manage my account and profile, so that I can keep my running history and control my social presence.
9. **Community:** As a social runner, I want to discover routes, groups, and posts, and interact with other runners, so that I can find running partners and ideas.
10. **Training activity:** As a regular runner, I want a calendar, weather information, distance goals, streaks, personal bests, and quests, so that I can follow my activity over time.
11. **Service health measurement:** As the project team, we want consent-based aggregate telemetry, so that we can identify feature failures, latency, crashes, and ANRs without collecting location or account identifiers.

### 6.2 User Acceptance Criteria

#### Acceptance 1 — Route generation and regeneration

- **Given** a user selects a start point, enters a distance of at least 0.5 km, and optionally selects a destination,
- **When** the user requests a route,
- **Then** the app displays up to three pedestrian route options with distance, elevation, signalized-crossing information, and a route briefing. Without a destination, the route request uses loop mode.
- **And** the app rejects an input below 0.5 km with a clear validation message, and the backend rejects a distance below 500 m.
- **And** when the user requests regeneration, the app sends a different `variation` value and shows progress. New candidates may still share streets when the routing service has no suitable alternative.
- **And** when route generation fails or the requested route cannot be produced, the app shows an understandable error instead of presenting a fabricated route.

#### Acceptance 2 — Place search and language

- **Given** the user enters a place keyword,
- **When** search runs,
- **Then** Korean searches use TMAP POI results and English searches use Google Places results, with localized place names where available.
- **And** changing the app language changes the UI and generated briefing language.

#### Acceptance 3 — Route management and sharing

- **Given** an authenticated user has generated, saved, or completed a route,
- **When** the user saves, renames, deletes, or shares the route,
- **Then** the route appears in the appropriate saved-route or community view, and a route link can open the route in RunTime or show it in Google Maps.
- **And** a user can reopen saved routes and start them again.

#### Acceptance 4 — Account management

- **Given** a new user submits valid registration information or a valid Google credential,
- **When** the user signs up or continues with Google,
- **Then** the app creates or opens the account and stores the authenticated session.
- **And** the user can log out, request a password reset, delete their account, and manage profile visibility and blocked users through the available account features.

#### Acceptance 5 — Pace plan

- **Given** the user enables Pace Guide, chooses a pace range from 2:00 to 10:00 per km, and optionally describes interval goals,
- **When** the user requests a plan,
- **Then** the app displays an editable plan that preserves the selected total distance and pace range and represents the requested pace sections when they can be interpreted.
- **And** the user can edit or remove pace sections before starting.
- **And** when the AI provider fails, the app still returns a rule-based fallback plan.

#### Acceptance 6 — Run tracking and recovery

- **Given** the user starts a route run or a free run and grants the required location permission,
- **When** location and motion updates arrive,
- **Then** the app updates distance, elapsed time, pace, route progress, and the runner marker, and allows pause, resume, and finish actions.
- **And** automatic pause activates after the runner is at or below 0.5 km/h for 2 seconds and resumes after the runner is at or above 1 km/h for 2 seconds.
- **And** off-route feedback uses route distance and GPS accuracy; the app does not automatically generate a replacement route.
- **And** leaving the run screen does not end tracking. An interrupted run can be restored from its local snapshot, and a completed run that could not upload remains queued for a later upload.

#### Acceptance 7 — In-run guidance and AI coaching

- **Given** a run is active,
- **When** the runner approaches a route turn, U-turn, uphill section, pace boundary, or kilometer split,
- **Then** the app provides the applicable rule-based voice cue and kilometer summary, subject to the user's pace-alert selections.
- **And** after a completed kilometer, the app sends split paces, the active plan, the next target, and nearby uphill summaries to the backend for a short AI coaching cue.
- **And** the regular kilometer summary and GPS tracking continue without waiting for the AI response. If the request fails or arrives after the run ends, only the AI cue is omitted.

#### Acceptance 8 — Run report

- **Given** a run has been completed and saved,
- **When** the user opens its report,
- **Then** the app displays distance, time, average pace, split results, and the pace target range where available.
- **And** an authenticated user can receive an AI coach comment, rate the run, and view a next-run recommendation; if AI generation fails, a rule-based fallback is used where available.

#### Acceptance 9 — Community and groups

- **Given** a user opens Community,
- **When** the user searches or refreshes the list,
- **Then** matching shared routes, groups, and posts are displayed according to the selected tab and filters.
- **And** authenticated users can share and review routes, follow or block users, create or join groups, send invites, exchange group messages, and post or interact with community content subject to permissions.

#### Acceptance 10 — Calendar, goals, and notifications

- **Given** an authenticated user opens Calendar or Challenge,
- **When** the data loads,
- **Then** the app displays recent activity, weather information, weekly/monthly goals, streaks, personal bests, and quest progress where data is available.
- **And** in-app and push notifications are created for supported social and group events, and notification categories can be configured in Settings.

#### Acceptance 11 — Consent-based telemetry

- **Given** the user has not enabled usage-stat sharing,
- **When** app events occur,
- **Then** the app does not upload telemetry. The user may opt in through the consent prompt or later change the setting.
- **And** with consent, the app may upload allow-listed feature outcomes, durations, coarse failure categories, app version, app-session events, uncaught app crashes, and supported Android ANR events.
- **And** telemetry excludes user/account IDs, device IDs, GPS coordinates, route geometry, place names, search text, written workout goals, credentials, crash text, and stack traces.

---

## 7. Non-functional Requirements

- **Responsiveness:** Initial telemetry targets are average route generation within 30 seconds, place search within 3 seconds, pace planning within 10 seconds, run report within 10 seconds, and live coaching within 10 seconds. These are evaluation targets, not guaranteed service-level agreements; external provider latency can exceed them.
- **Route quality:** The system requests walking routes from TMAP Pedestrian API and ranks generated candidates using distance fit, elevation, and signalized-crossing information. Route geometry may overlap or include a U-turn when alternatives are unavailable; users can request another candidate set.
- **Availability and recovery:** The Django service and PostgreSQL database run on Render. Route planning, AI services, and community features require a network connection. Run tracking remains local while active; interrupted snapshots and failed run uploads are stored on the device for recovery/retry.
- **Localization:** The Android app supports Korean and English UI and sends the selected language to relevant backend features.
- **Privacy:** Telemetry is disabled by default and can be disabled in Settings. The server accepts only the documented telemetry schema and stores telemetry without a user or device identifier. A scheduled retention command removes events older than 90 days.
- **Security:** Provider API keys remain in server environment variables. Authenticated endpoints use token authentication. Private group access and account-scoped route/run data are enforced by the backend.
- **Crash and ANR scope:** With telemetry consent, the app records a generic uncaught Android app-crash event. On supported Android versions, historical ANRs are detected on a later app launch. Native crashes and detailed crash diagnostics are not collected.
- **Accessibility and safety:** The app provides voice guidance to reduce the need to watch the screen while running. Route output is a navigation aid and does not guarantee sidewalk availability, construction status, or real-world safety.

### Initial Product Telemetry Targets

| Flow | Initial success target | Average response-time target |
| :--- | :---: | :---: |
| Route generation | 90% | 30 s |
| Place search | 85% | 3 s |
| Pace planning | 90% | 10 s |
| Run report | 85% | 10 s |
| Live coaching | Diagnostic; review after collection | 10 s |
| Run completion | Diagnostic ratio; no target | — |

The ANR rate target is below 1%. Telemetry does not identify individual testers, so task-level independent completion must be recorded separately during UAT or beta testing.

---

## 8. User Interface Requirements

The UI requirements supplement the current app wireframe. The final screens use a five-tab navigation bar: Calendar, Community, Run, Challenge, and My Page.

![RunTime route-planning wireframe](https://github.com/user-attachments/assets/1846972d-48cf-43e9-b044-907beccdaeb1)

```mermaid
flowchart TD
    Start["Run tab"] --> Mode["Free run or route planning"]
    Mode --> Inputs["Start, optional destination, distance ≥ 0.5 km"]
    Inputs --> Plan["Optional pace plan and route preferences"]
    Plan --> Result["Route options, map, briefing"]
    Result -->|"Regenerate"| Result
    Result -->|"Start"| Run["Run tracking and voice guidance"]
    Run --> Report["Run report and next-run recommendation"]
    Inputs -->|"Invalid distance or request failure"| Error["Inline error and retry path"]
    Run -->|"Network lost at upload"| Pending["Keep run locally and retry upload later"]
```

- **Route input:** Shows Free Run and route-planning modes. Route mode accepts a start, optional destination, and distance; values below 0.5 km are rejected with an inline message. Pace Guide is optional and available for route and free runs.
- **Pace planning:** Shows an optional 2:00–10:00 per-km range, slow/fast alert choices, a natural-language interval request, and an editable generated plan.
- **Route results:** Shows up to three candidate cards and the selected route on the map, elevation/crossing details, briefing, save/share/run actions, and a regeneration control with progress feedback. The cards must not obscure the map's primary route information.
- **Run screen:** Shows map, direction and completed-route rendering, runner location, distance/time/pace, route progress, alert banners, voice guidance, and pause/resume/end controls. Leaving the screen does not end the run.
- **Run report:** Shows summary metrics, split/pace visualization, AI comment, rating, and next-run recommendation when available. The user can revisit saved reports from run history.
- **Social and daily-use screens:** Community supports search and refresh; route sharing uses a link. Calendar, Challenge, My Page, profiles, groups, posts, settings, and notifications expose the features described in the functional requirements.
- **Failure states:** Invalid input, missing permission, no route, server/provider failure, lost network, and unavailable AI output must provide an understandable message or fallback and a recoverable next action where possible.

