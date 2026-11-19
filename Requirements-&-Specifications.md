# Requirements & Specifications

## 1. Document Revision History

| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v0.1.0 | 2026-09-29 | Initial draft for Iteration 1 | SoonYoung Park |
| v0.1.1 | 2026-09-30 | Updated scope management and functional requirements | SoonYoung Park |
| v0.1.2 | 2026-10-06 | Updated the backend stack to Django, the routing module to the TMAP Pedestrian API, and the GeoJSON standard alignment | SoonYoung Park |
| v0.1.3 | 2026-10-09 | Updated Iteration 1 MVP scope to include point-to-point routes, POI search, and bilingual UI; revised latency specifications | SoonYoung Park |
| v0.2.0 | 2026-10-21 | Iteration 2: added account management, elevation and traffic signal data, route scoring with up to three options, and route naming; added swipe-to-delete; updated scope, user stories, and latency specifications | Yewon Lee |
| v0.3.0 | 2026-11-06 | Iteration 3: aligned requirements to the current release, including route sharing, reviews, community board, running groups, GPS run tracking, and profile/community workflows | Anton |
| v0.3.1 | 2026-11-18 | “Continue with Google” now signs up new users directly (Acceptance 4) | Yewon Lee |
| v0.4.0 | 2026-11-20 | Iteration 4: aligned requirements to the current `iteration-4-demo`, including run coaching and pace maker, voice guidance, free runs, off-route detection and auto-pause, follow and notifications, calendar, weather, challenges, route recommendation, English place search with Google Places, telemetry, and Render deployment; added User Stories 8–11 and updated the scope, acceptance criteria, non-functional requirements, and UI requirements | Yewon Lee |

---

## 2. Project Abstract

RunTime is an AI-powered urban running app that creates loop and point-to-point routes for runners who want to stay on walkable streets with fewer interruptions from traffic signals, crossings, and steep climbs. Standard navigation apps often do not provide loop routes and tend to favor highly trafficked roads, while fitness heatmaps do not account for route quality at the street level.

RunTime addresses these gaps with a practical hybrid approach. It samples walkable OpenStreetMap network segments to generate candidate routes, scores them by distance, elevation, and signalized crossings, and presents up to three options to the user. Each route is returned in GeoJSON (RFC 7946), elevation and slope information are calculated, and Gemini produces a pre-run briefing based on the route. TMAP is used for Korean place search, and the Google Places API is used for English place search.

This project is currently in Iteration 4. The app now covers the whole training loop: the runner plans a run from a goal sentence and a target pace, runs it with voice guidance and pace alerts, reviews a run report with a coach comment, and gets a recommendation for the next run. Follow, notifications, a running calendar, weather briefings, and challenges bring runners back between runs. The backend is deployed on Render so the app can be used outside the local network.

---

## 3. Target Customer

- **Urban Runners:** Runners who want to maintain a steady pace with fewer interruptions from traffic lights, pedestrian crossings, or steep inclines.
- **Travelers & Neighborhood Visitors:** Runners in unfamiliar areas, including English-speaking visitors, who need a safe loop or point-to-point route starting from their current location.
- **Goal-Oriented Runners:** Runners who train toward a pace or distance goal and want a plan, in-run pace feedback, and a report after each run.
- **Social Training Participants:** Users who want to share routes, follow other runners, join running groups, participate in community discussions, and track training progress with others.

---

## 4. Scope Management

| In-Scope (Iteration 4) | In-Scope (Supporting Features) | Next Iterations Scope | Out-of-Scope |
| :--- | :--- | :--- | :--- |
| • Generate loop and point-to-point routes from a start point, an optional destination, and a target distance, or start a free run without a route | • Account management: sign-up, log-in, log-out, Google sign-in and sign-up, and account deletion | • AI coaching advice during the run (for example, at each kilometer) | • Preferred path selection (e.g., parks and greenways) |
| • Search for places with TMAP (Korean) and Google Places (English) | • Save, rename, delete, and run saved routes again | • Use run reports and ratings to tune route scoring and recommendation weights | • Rerouting when the runner leaves the route |
| • Run plan from a goal sentence: pace range, editable pace sections, and slow/fast alerts | • Share and review routes; sort shared routes by recommendation, popularity, rating, and reviews | • Offline route viewing and local map caching | • Full route discovery marketplace or social feed monetization |
| • Run tracking with GPS/IMU fusion, auto-pause, off-route detection, and running in the background | • Follow users, view public profiles, and filter routes, groups, and posts by followed users | • Ground-truth accuracy report for traffic signals and elevation | • Wear OS and iOS apps |
| • Voice guidance: pace alerts, turns and U-turns, uphill sections, off-route and rejoin, finish, and kilometer summaries | • Running groups (public or private with a password), invites, group chat, and the community board | • Instrumented UI tests for the main flows | |
| • Run report with splits against the target pace, a coach comment, and a next-run recommendation | • In-app and push notifications with per-type settings | • Revise telemetry targets using collected results | |
| • Score routes and show up to three recommendations, with elevation, slope colors, and signalized-crossing counts | • Running calendar, weather and fine-dust briefing, weekly/monthly goals, streaks, personal bests, and lifetime quests | | |
| • Support Korean and English | • Opt-in anonymous telemetry with a staff dashboard; deployment on Render | | |

---

## 5. Competitive Landscape

| Feature | Standard Maps (Kakao/Naver) | Fitness Apps (Garmin/NRC) | RunTime (Ours) |
| :--- | :---: | :---: | :---: |
| Loop routes starting and ending at the same point | X | O | **O** |
| Routes use walkable roads and paths | O | X | **O** |
| Avoidance of traffic signals and crossings | X | X | **O** |
| Elevation profile and elevation gain | X | Partial | **O** |
| Run plan from a natural-language goal | X | Partial | **O** |
| Voice pace alerts and turn guidance | Partial | O | **O** |
| Shared running routes, groups, and follow | X | Partial | **O** |

---

## 6. Functional Requirements

### 1. User Stories

The user stories follow the Connextra format (`As a <role>, I want to <capability>, so that <benefit>`) and cover the current product scope.

- **User 1 (Route Generation and Briefing):**  
  As a runner visiting an unfamiliar area, I want to generate a loop or point-to-point route for a target distance and receive a pre-run briefing, so that I can run smoothly at a steady pace.

- **User 2 (Place Search and Language Preference):**  
  As a local or international urban runner, I want to search for start and end points by place name in Korean or English and switch the app language, so that I can plan a run easily.

- **User 3 (Route Management: Save, Rename, and Delete):**  
  As a runner managing my routes, I want to save generated routes, give them names, and delete routes I no longer need, so that I can find routes I want to run again and keep my saved list organized.

- **User 4 (Account Management):**  
  As a runner, I want to sign up, log in with a password or Google account, log out, and delete my account, so that my saved routes and community activity are linked to my account and I stay in control of my data.

- **User 5 (Choosing Among Route Options):**  
  As a runner who wants a smooth run, I want to compare route options by distance, elevation gain, and number of signalized crossings, so that I can choose the route that suits me.

- **User 6 (Run Tracking):**  
  As a runner, I want to run a route or run freely while the app tracks my distance, time, and location, pauses when I stop, and warns me when I leave the route, so that my record is accurate and I can follow the course.

- **User 7 (Community, Groups, and Route Sharing):**  
  As a social runner, I want to share routes, review shared routes, follow runners, join running groups, and post to the community board, so that I can discover routes and train with other runners.

- **User 8 (Run Plan and Pace Maker):**  
  As a runner with a goal, I want to describe my goal in a sentence and set a target pace range with alerts, so that I get a plan I can edit and am told during the run when I am too slow or too fast.

- **User 9 (Voice Guidance):**  
  As a runner who does not want to look at the phone, I want spoken cues for turns, hills, leaving the route, the finish, and each kilometer, so that I can follow the route and my pace without stopping.

- **User 10 (Run Report and Next Run):**  
  As a runner after a run, I want to see my splits against my target pace, a short coach comment, and a recommendation for my next run, so that I know how I did and what to do next.

- **User 11 (Motivation and Daily Use):**  
  As a regular runner, I want a running calendar, a weather and fine-dust briefing, distance goals, streaks, personal bests, quests, and notifications, so that I stay motivated and know when it is a good time to run.

---

### 2. User Acceptance Criteria

- **Acceptance 1 (for User 1 - Route Generation and Briefing):**
  * **Given** the user enters a starting location, an optional destination, and a target distance in kilometers,
  * **When** the user taps the “Generate” button,
  * **Then** the app displays a route within ±10% of the requested distance, along with an LLM-generated pre-run briefing. Without a destination, the route is a loop that returns to the start.
  * **And** if the requested distance requires the app to fall back to the shortest-path logic, the app displays a clear notice using `is_shortest_path`.

- **Acceptance 2 (for User 2 - Place Search and Bilingual UI):**
  * **Given** the user enters a location keyword in the search bar,
  * **When** the search request is sent,
  * **Then** the app displays the top results from TMAP when the app language is Korean, and from Google Places when it is English, with each place's name in both languages.
  * **And** when the user changes the language in Settings, the app switches the UI, place names, and briefing language between Korean and English.

- **Acceptance 3 (for User 3 - Route Management):**
  * **Given** the user is viewing a generated route,
  * **When** the user taps “Save,”
  * **Then** the route is added to their saved routes on My Page.
  * **Given** the user is viewing their saved routes on My Page,
  * **When** they select a route and tap “Delete,” or swipe the route left and tap “Delete” (or swipe it far enough to delete),
  * **Then** the route is removed from the saved list.
  * **Given** a saved route has no name,
  * **When** the user opens it and enters a name,
  * **Then** the new name appears on My Page. If the route has no name, the app displays “start → end [distance].”

- **Acceptance 4 (for User 4 - Account Management):**
  * **Given** a new user enters a username, a valid email address, and a password of at least eight characters twice,
  * **When** the user taps “Sign up,”
  * **Then** an account is created and the user is logged in. If the username or email is already in use, the app displays an error.
  * **And** “Continue with Google” logs in an existing user with the same email address. If no account uses that email address, it creates an account from the Google profile and logs the user in, without opening the sign-up page.
  * **And** tapping “Log out” in Settings and confirming clears the session. If the session expires, the app returns the user to the log-in page.
  * **And** “Delete account” in Settings, confirmed with the password (if the account has one), deletes the account and its data.

- **Acceptance 5 (for User 5 - Route Options):**
  * **Given** the user generates a route,
  * **When** the result screen opens,
  * **Then** the app shows up to three route options, each with its distance, elevation gain, and number of signalized crossings. The highest-scoring option is marked “Recommended.”
  * **And** tapping an option updates the map, slope colors, elevation information, and briefing to match that route. Tapping “Save” saves the selected route.

- **Acceptance 6 (for User 6 - Run Tracking):**
  * **Given** the user starts a run from a route result, a saved route, or a free run,
  * **When** the app receives GPS and motion updates,
  * **Then** it records elapsed time, total distance, and the current location, and the user can pause, resume, or end the run.
  * **And** the run pauses automatically after 2 seconds at or below 0.5 km/h and resumes after 2 seconds at or above 1 km/h.
  * **And** on a route, the app shows an off-route warning after the runner stays more than 40 m from the route (more if GPS accuracy is low) for 4 seconds, and clears it when the runner returns to the route.
  * **And** closing the run screen keeps the run going, and a “Running” bar opens the run screen again.
  * **And** when the user ends the run, the run is stored under the user account and the run report opens. A free run is saved as a new route.

- **Acceptance 7 (for User 7 - Community, Groups, and Route Sharing):**
  * **Given** a signed-in user opens a saved route or generated route,
  * **When** they choose to share it or post a review,
  * **Then** the route becomes available in the community route list and can be reviewed by other users.
  * **And** when the user creates a running group, posts to the board, or joins a group, the relevant item is visible in the community tabs and remains tied to the user’s account.
  * **And** when the user follows another runner, the “Following” filter shows only that runner's routes, groups, and posts. A private group can be joined with its password or an invite from a mutual follower.

- **Acceptance 8 (for User 8 - Run Plan and Pace Maker):**
  * **Given** the user turns on the pace maker, sets a pace range between 2:00 and 10:00 per km, and writes a goal such as “run the last 1 km at 5:00,”
  * **When** the user requests a plan,
  * **Then** the app shows a plan with the selected distance and pace range unchanged and a pace section for the last 1 km. The user can edit, add, or delete sections.
  * **And** if slow alerts are on, the app speaks a “too slow” alert when the pace stays at least 30 seconds per km slower than the target for 10 seconds while the runner moves at 3 km/h or faster. Fast alerts work the same way. Each alert plays at most once per section.
  * **And** if the LLM fails, the app still shows a plan built from rules.

- **Acceptance 9 (for User 9 - Voice Guidance):**
  * **Given** the user is running a route with the run screen open,
  * **When** the runner approaches a turn, a U-turn, or an uphill section, leaves or rejoins the route, or reaches the finish,
  * **Then** the app speaks a cue once for each event (a turn 100 m ahead and again within 20 m; an uphill section within 200 m).
  * **And** at each whole kilometer, the app speaks the distance, elapsed time, and average pace, even when the run screen is closed.

- **Acceptance 10 (for User 10 - Run Report and Next Run):**
  * **Given** the user has ended a run,
  * **When** the run report opens,
  * **Then** it shows the distance, time, average pace, a pace chart with the target band, and each split marked fast, slow, or in range against its section's target.
  * **And** a logged-in user sees a coach comment and a next-run recommendation (run type, distance, rest days, and reason), can rate the run from 1 to 5 stars, and can make a route for the recommended run.

- **Acceptance 11 (for User 11 - Motivation and Daily Use):**
  * **Given** a logged-in user opens the Calendar tab,
  * **When** the tab loads,
  * **Then** it shows the last weather briefing immediately and updates it for the current location, and shades each day by the distance run.
  * **And** the Challenge tab shows weekly and monthly goal progress, the current and best streak, personal bests, and 24 lifetime quests with progress.
  * **And** follows, invites, group activity, post likes and comments, and route reviews create in-app notifications and push messages, and each type can be turned off in Settings.

---

## 7. Non-functional Requirements

- **Response Latency:** Generating route options and LLM briefings should typically take no more than 10 seconds. In Seoul, generation takes 6–10 seconds using the local street network. Outside Seoul, the app retrieves map data from public map servers and enforces a maximum server timeout of 35 seconds. If the request times out, the app returns an appropriate fallback notice with HTTP 503.
- **Place Search Latency:** Place search should return within 1 second in both languages, so that results appear while the user types. Korean search uses TMAP (about 0.5 s). English search uses Google Places (about 0.3–0.5 s) instead of translating TMAP results with Gemini, which took 4–8 seconds.
- **Run Plan and Report Latency:** LLM calls for plans, coach comments, and recommendations time out after 10 seconds and fall back to rule-based results.
- **Accuracy:** Generated loop routes must be within ±10% of the requested distance.
- **Reliability:** Routes must use only OpenStreetMap ways that pass the OSMnx walking filter. Route generation in Seoul must not depend on public map servers. If elevation lookup fails, the app must still return the route. A run must keep recording when the run screen is closed or the phone is locked.
- **Availability:** The backend runs on Render with a managed PostgreSQL database and the prebuilt Seoul street graph, so the app works on devices outside the local network.
- **Security:** Passwords must never be stored on the device. Session tokens must be stored locally and revoked on log-out. Debug logs must not include authentication request bodies or tokens. Private group passwords are stored hashed.
- **Privacy & Device Data:** The app may request location and motion permissions while generating a route or tracking a run. These permissions are used only for route generation, group proximity, and training summaries, and user activity must not be exposed outside the user’s authorized community context. Free-run routes are trimmed by 200 m at each end before they are saved.
- **Telemetry:** Usage events are sent only after the user opts in, and the user can turn them off at any time. Events must not contain an account or device identifier, location, search text, written plans, credentials, or crash details, and are deleted after 90 days.

### Initial Success Metrics (Telemetry)

These targets were set in Iteration 4 and will be reviewed against collected results.

| Task | Success target | Average latency target |
| :--- | :---: | :---: |
| Route generation | 90% | 30 s |
| Place search | 85% | 3 s |
| Pace plan | 90% | 10 s |
| Run report | 85% | 10 s |

Run completion is tracked as a ratio for diagnosis, not as a target. Authentication has no target, because rejected passwords are an expected outcome.

---

## 8. User Interface Requirements (Wireframe)

<img width="3024" height="3024" alt="IMG_4031" src="https://github.com/user-attachments/assets/1846972d-48cf-43e9-b044-907beccdaeb1" />

- **Bottom Navigation:** Five tabs: Calendar, Community, Run (a round button in the center), Challenge, and My Page. While a run is active, a “Running” bar above the tabs shows the distance and time.
- **Log-in / Sign-up Pages:** Username and password fields with show/hide controls, sign-up validation messages, “Continue with Google” button, and theme and language buttons.
- **Run Tab (Route Input):** Free run or route mode, start point and optional destination with place search, distance input, route preferences, and an optional pace maker (pace range slider, slow/fast alert switches, goal text, and a plan card with editable pace sections).
- **Route Result Page:** Up to three route option boxes showing distance, elevation gain, and number of signalized crossings; a map with slope-colored routes; distance summary; shortest-path notice; elevation information; and LLM pre-run briefing.
- **Run Screen:** Map that follows and rotates with the runner, route direction arrows, the completed part in a lighter color, the runner's trail, turn and U-turn prompts, off-route banner, distance, time, and pace, Pause/Resume and End buttons, and an X button that leaves the screen without ending the run.
- **Run Report:** Distance, time, average pace, pace chart with the target band, splits with target ranges, coach comment, star rating, and next-run recommendation.
- **Calendar Tab:** Weather and fine-dust cards, a monthly calendar shaded by distance, and the day's runs and group runs.
- **Community Tab:** Shared routes (with sorting and a “Following” filter), running groups, and the board. Tapping a user opens their profile with a Follow button.
- **Challenge Tab:** Weekly and monthly goals, streaks, personal bests (zero with its unit when there is no record), and the quest checklist.
- **My Page:** Profile card with follow counts, running style, saved routes and run history (with “Run again”), group invites, and a Settings button.
- **Settings:** Theme and language dropdowns, notification switches, usage telemetry switch, log out, and account deletion.
- **Notification Bell:** On the Calendar, Community, and Challenge tabs, with the unread count.
