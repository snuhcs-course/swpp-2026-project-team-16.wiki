# Requirements & Specifications

## 1. Document Revision History

| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v0.1.0 | 2026-09-29 | Initial draft for Iteration 1 | SoonYoung Park |
| v0.1.1 | 2026-09-30 | Updated scope management and functional requirements | SoonYoung Park |
| v0.1.2 | 2026-10-06 | Updated the backend stack to Django, the routing module to the TMAP Pedestrian API, and the GeoJSON standard alignment | SoonYoung Park |
| v0.1.3 | 2026-10-09 | Updated Iteration 1 MVP scope to include point-to-point routes, POI search, and bilingual UI; revised latency specifications | SoonYoung Park |
| v0.2.0 | 2026-10-21 | Iteration 2: added account management, elevation and traffic signal data, route scoring with up to three options, and route naming; added swipe-to-delete; updated scope, user stories, and latency specifications | Yewon Lee |

---

## 2. Project Abstract

RunTime is an AI-powered app that generates running routes for urban runners. Standard navigation apps often do not provide loop routes and tend to favor main roads with frequent traffic lights. Fitness heatmaps, meanwhile, do not account for conditions at the street level.

RunTime addresses these limitations with a practical hybrid approach. It samples waypoints on a walkable OpenStreetMap network using OSMnx to generate loop and point-to-point routes. It estimates elevation gain using Open-Meteo and counts traffic signals along each route using OpenStreetMap data. A scoring function ranks the candidate routes, and the app presents up to three options. Route geometry is returned in GeoJSON (RFC 7946) format, and Gemini generates a pre-run briefing based on the route data. TMAP is used to search for places (POIs).

---

## 3. Target Customer

- **Urban Runners:** Runners who want to maintain a steady pace with fewer interruptions from traffic lights, pedestrian crossings, or steep inclines.
- **Travelers & Neighborhood Visitors:** Runners in unfamiliar areas who need a safe loop or point-to-point route starting from their current location.

---

## 4. Scope Management

| In-Scope (Iteration 1 MVP) | In-Scope (Iteration 2) | Next Iterations Scope | Out-of-Scope |
| :--- | :--- | :--- | :--- |
| • Generate routes based on user input (start point, optional end point, and distance) | • Account management: sign-up, log-in, log-out, and Google sign-in | • Run tracking (GPS, background recording, and run summaries) and run history | • Preferred path selection (e.g., parks and greenways) |
| • Search for start and end points using TMAP POI search | • Elevation analysis and slope colors on the map | • Turn-by-turn voice guidance and off-route detection | |
| • Generate an AI pre-run briefing using Gemini | • Count traffic signals along each route | • Route reviews (star ratings and comments) | |
| • Save routes to the user’s account | • Score routes and show up to three options | • Map natural-language preferences to route-scoring weights | |
| • Delete saved routes | • Generate briefings from route data, including elevation gain, traffic signals, and uphill sections | • Route sharing, route discovery, and running groups | |
| • Support Korean and English | • Name or rename routes; swipe to delete routes on My Page | • Offline route viewing | |

---

## 5. Competitive Landscape

| Feature | Standard Maps (Kakao/Naver) | Fitness Heatmaps (Garmin/NRC) | RunTime (Ours) |
| :--- | :---: | :---: | :---: |
| Loop routes starting and ending at the same point | X | O | **O** |
| Routes use walkable roads and paths | O | X | **O** |
| Avoidance of traffic signals and crossings | X | X | **O** |
| Elevation profile and elevation gain | X | Partial | **O** |
| Personalized LLM pace briefing | X | X | **O** |

---

## 6. Functional Requirements

### 1. User Stories

The core user stories follow the Connextra format (`As a <role>, I want to <capability>, so that <benefit>`) and reflect the MVP scope.

- **User 1 (Route Generation and Briefing):**  
  As a runner visiting an unfamiliar area, I want to generate a loop or point-to-point route for a target distance and receive a pre-run briefing, so that I can run smoothly at a steady pace.

- **User 2 (Place Search and Language Preference):**  
  As a local or international urban runner, I want to search for start and end points by place name and switch the app language between Korean and English, so that I can plan a run easily.

- **User 3 (Route Management: Save, Rename, and Delete):**  
  As a runner managing my routes, I want to save generated routes, give them names, and delete routes I no longer need, so that I can find routes I want to run again and keep my saved list organized.

- **User 4 (Account Management):**  
  As a runner, I want to sign up, log in with a password or Google account, and log out, so that my saved routes are linked to my account.

- **User 5 (Choosing Among Route Options):**  
  As a runner who wants a smooth run, I want to compare route options by distance, elevation gain, and number of traffic signals, so that I can choose the route that suits me.

---

### 2. User Acceptance Criteria

- **Acceptance 1 (for User 1 - Route Generation and Briefing):**
  * **Given** the user enters a starting location, an optional ending location, and a target distance in kilometers,
  * **When** the user taps the “Generate” button,
  * **Then** the app displays a route within ±10% of the requested distance, along with an LLM-generated pre-run briefing.
  * **And** if the requested distance requires the app to fall back to the shortest-path logic, the app displays a clear notice using `is_shortest_path`.

- **Acceptance 2 (for User 2 - Place Search and Bilingual UI):**
  * **Given** the user enters a location keyword in the search bar,
  * **When** the search request is sent,
  * **Then** the app displays the top TMAP POI search results.
  * **And** when the user taps the language toggle, the app switches the UI and briefing language between Korean and English.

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
  * **And** “Continue with Google” logs in an existing user with the same email address or opens the sign-up page with that email address filled in.
  * **And** tapping “Log out” and confirming clears the session. If the session expires, the app returns the user to the log-in page.

- **Acceptance 5 (for User 5 - Route Options):**
  * **Given** the user generates a route,
  * **When** the result screen opens,
  * **Then** the app shows up to three route options, each with its distance, elevation gain, and number of traffic signals. The highest-scoring option is marked “Recommended.”
  * **And** tapping an option updates the map, slope colors, elevation information, and briefing to match that route. Tapping “Save” saves the selected route.

---

## 7. Non-functional Requirements

- **Response Latency:** Generating route options and LLM briefings should typically take no more than 10 seconds. In Seoul, generation takes 6–10 seconds using the local street network. Outside Seoul, the app retrieves map data from public map servers and enforces a maximum server timeout of 35 seconds. If the request times out, the app returns an appropriate fallback notice with HTTP 503.
- **Accuracy:** Generated loop routes must be within ±10% of the requested distance.
- **Reliability:** Routes must use only OpenStreetMap ways that pass the OSMnx walking filter. Route generation in Seoul must not depend on public map servers. If elevation lookup fails, the app must still return the route.
- **Security:** Passwords must never be stored on the device. Session tokens must be stored locally and revoked on log-out. Debug logs must not include authentication request bodies or tokens.

---

## 8. User Interface Requirements (Wireframe)

<img width="3024" height="3024" alt="IMG_4031" src="https://github.com/user-attachments/assets/1846972d-48cf-43e9-b044-907beccdaeb1" />

- **Home Input Page:** Location input and POI search, optional end point, distance slider or input field, and language toggle.
- **Log-in / Sign-up Pages:** Username and password fields with show/hide controls, sign-up validation messages, “Continue with Google” button, and language toggle.
- **Route Result Page:** Up to three route option boxes showing distance, elevation gain, and number of traffic signals; a map with slope-colored routes; distance summary; shortest-path notice; elevation information; and LLM pre-run briefing.
- **My Page:** List of saved routes, showing each route’s name or “start → end [distance]”; swipe-to-delete; route detail view with rename and delete options; and account menu with log-out.