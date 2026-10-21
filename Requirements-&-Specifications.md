# Requirements & Specifications

## 1. Document Revision History
| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v0.1.0 | 2026-09-29 | Initial draft for Iteration 1 | SoonYoung Park |
| v0.1.1 | 2026-09-30 | Scope Management Changes & Functional Requirements Part | SoonYoung Park |
| v0.1.2 | 2026-10-06 | Updated backend stack (Django), routing module (TMAP Pedestrian API), and GeoJSON standard alignment | SoonYoung Park |
| v0.1.3 | 2026-10-09 | Updated In-Scope MVP features (Point-to-Point, POI Search, Bilingual UI) and latency specs | SoonYoung Park |
| v0.2.0 | 2026-10-21 | Iteration 2: account management, elevation & traffic signals, route scoring with 3 options, route naming, swipe-to-delete; updated scope, user stories, and latency | Yewon Lee |

---

## 2. Project Abstract
RunTime is an AI-driven running route generator for urban runners. Standard navigation tools often fail to create returning loop routes and prioritize main roads with frequent traffic lights, while fitness heatmaps ignore micro-conditions. RunTime solves this via a pragmatic hybrid pipeline: geometric waypoint sampling on an OpenStreetMap walking network (OSMnx) for returning loops and point-to-point routes, measuring elevation gain (Open-Meteo) and traffic signals (OpenStreetMap) for each candidate, ranking candidates with a scoring function and offering the top 3 to the user, outputting geometry in GeoJSON (RFC 7946) standard, and utilizing LLMs (Gemini) to deliver pre-run briefings based on the measured route data. TMAP is used for place (POI) search.

---

## 3. Target Customer
- **Urban Runners:** Runners who want to maintain a consistent pace without frequent stops from traffic lights, pedestrian crossings, or steep inclines.
- **Travelers & Neighborhood Visitors:** Runners in unfamiliar areas who need safe running routes (loops or point-to-point) starting directly from their current location.

---

## 4. Scope Management
| In-Scope (Iteration 1 MVP) | In-Scope (Iteration 2) | Next Iterations Scope | Out-of-Scope |
| :--- | :--- | :--- | :--- |
| • Route generation based on user input (Start point, optional End point, distance) | • Account management: sign-up, log-in, log-out, Google sign-in | • Run tracking (GPS, background recording, run summary) and run history | • Preferred path selection (e.g., parks, greenways) |
| • TMAP POI Place Search for start/end points | • Elevation analysis and slope colors on the map | • Turn-by-turn voice guidance, off-route detection | |
| • AI LLM (Gemini) pre-run briefing about generated route | • Traffic signal counting per route | • Route review (star rating, comment) | |
| • Ability to save & store routes per user in app | • Route scoring and top 3 route options | • LLM preference mapping (natural language to scoring weights) | |
| • Ability to delete saved routes | • Data-based LLM briefing (measured climb, signals, uphill positions) | • Route sharing, explore, running groups | |
| • Bilingual UI support (Korean & English) | • Route naming / renaming, swipe-to-delete in My Page | • Offline route view | |


## 5. Competitive Landscape
| Feature | Standard Maps (Kakao/Naver) | Fitness Heatmaps (Garmin/NRC) | RunTime (Ours) |
| :--- | :---: | :---: | :---: |
| Point-A-to-Point-A Returning Loop | X | O | **O** |
| Guaranteed Real-world Walkability | O | X | **O** |
| Signal/Crosswalk Obstacle Avoidance | X | X | **O** |
| Elevation Gain Profile & Caching | X | Partial | **O** |
| LLM Personalized Pace Briefing | X | X | **O** |

---

## 6. Functional Requirements

### 1. User Stories

We defined our core user stories using the Connextra format (`As a <role>, I want to <capability>, so that <benefit>`) based on our MVP scope.

- **User 1 (Loop & Point-to-Point Route Generation with Briefing):**
  As a traveling runner who is unfamiliar with local routes, I want to request a loop route or point-to-point route of my target distance with an LLM briefing, so that I can complete a smooth run at a steady pace.

- **User 2 (Place Search & Language Preference):**
  As an international or local urban runner, I want to search for starting/ending points by place name and switch the app language (Korean/English), so that I can easily plan my run regardless of language barriers.

- **User 3 (Route Management - Save, Rename & Delete):**
  As a runner managing my routes, I want to save a generated route to my personal list, give it a name, and delete routes that I no longer need, so that I can easily find and run good routes again and keep my saved list clean.

- **User 4 (Account Management):**
  As a runner, I want to sign up, log in (with a password or my Google account), and log out, so that my saved routes stay in my own account.

- **User 5 (Choosing Among Route Options):**
  As a runner who wants a smooth run, I want to compare a few route options by distance, elevation gain, and number of traffic lights, so that I can pick the route that fits me.


---

### 2. User Acceptance Criteria

- **Acceptance 1 (for User 1 - Route Generation & Briefing):**
  * **Given** the user sets a starting location (and optional end location) and inputs a target distance (in km),
  * **When** the user taps the "Generate" button,
  * **Then** the app displays a route matching the parameters within a ±10% distance margin, along with an LLM-generated pre-run briefing.
  * **And** if distance parameters trigger fallback shortest path logic, a clear notice (`is_shortest_path`) is provided to the user.

- **Acceptance 2 (for User 2 - Place Search & Bilingual UI):**
  * **Given** the user types a location keyword in the search bar,
  * **When** the search request is sent,
  * **Then** top TMAP POI search results are returned and displayed.
  * **And** when the language toggle button is tapped, the entire UI and briefings switch between Korean and English.

- **Acceptance 3 (for User 3 - Route Save & Delete Management):**
  * **Given** the user is viewing a generated route,
  * **When** the user taps the "Save" button,
  * **Then** the route is stored in their saved route list on My Page.
  * **Given** the user is viewing their list of saved routes in My Page,
  * **When** the user selects a route and taps "Delete", or swipes the route left and taps "Delete" (or swipes it far),
  * **Then** the route is removed from the saved list.
  * **Given** a saved route without a name,
  * **When** the user opens it and renames it,
  * **Then** the new name is shown in My Page; without a name, "start -> end [distance]" is shown.

- **Acceptance 4 (for User 4 - Account Management):**
  * **Given** a new user enters a username, a valid email, and a password of 8+ characters (entered twice),
  * **When** the user taps "Sign up",
  * **Then** an account is created and the user is logged in; a duplicate username or email shows an error.
  * **And** "Continue with Google" logs in an existing user with the same email, or opens sign-up with the email filled in.
  * **And** "Log out" (with confirmation) clears the session; if the session expires, the app returns to log-in.

- **Acceptance 5 (for User 5 - Route Options):**
  * **Given** the user generates a route,
  * **When** the result screen opens,
  * **Then** up to 3 route options are shown as boxes (distance, elevation gain, traffic lights), the best-scored one marked "Recommended".
  * **And** tapping a box switches the map (with slope colors), elevation information, and briefing to that route, and "Save" saves that route.

---

## 7. Non-functional Requirements
- **Response Latency:** Generating route options with LLM briefings should typically complete within 10 seconds (measured 6-10s in Seoul with the local street graph). Outside Seoul, map data comes from public map servers; a maximum server timeout of 35 seconds is enforced with an appropriate fallback notice (HTTP 503).
- **Accuracy:** Generated loop routes must stay within a ±10% margin of error relative to the user-requested distance.
- **Reliability:** Routes use only OpenStreetMap ways that pass the OSMnx walking filter. Route generation in Seoul does not depend on public map servers (local street graph). If elevation lookup fails, routes are still returned without elevation.
- **Security:** Passwords are never stored on the device; the session token is stored locally and revoked on log-out. Debug logs do not include authentication request bodies or tokens.

---

## 8. User Interface Requirements (Wireframe)

<img width="3024" height="3024" alt="IMG_4031" src="https://github.com/user-attachments/assets/1846972d-48cf-43e9-b044-907beccdaeb1" />


- **Home Input Page:** Location input/POI search, optional end point, distance slider/input, language toggle button.
- **Log-in / Sign-up Pages:** Username and password fields (with show/hide), sign-up validation messages, "Continue with Google", language toggle.
- **Route Result Page:** Up to 3 route option boxes (distance, elevation gain, traffic lights), map with slope-colored route, distance summary, shortest path notice, elevation information, and LLM pre-run briefing box.
- **My Page:** List of saved user routes (name or "start -> end [distance]"), swipe left to delete, detail view with rename and delete, account menu with log-out.