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

---

## 2. Project Abstract

RunTime is an AI-powered urban running app that creates loop and point-to-point routes for runners who want to stay on walkable streets with fewer interruptions from traffic signals, crossings, and steep climbs. Standard navigation apps often do not provide loop routes and tend to favor highly trafficked roads, while fitness heatmaps do not account for route quality at the street level.

RunTime addresses these gaps with a practical hybrid approach. It samples walkable OpenStreetMap network segments to generate candidate routes, scores them by distance, elevation, and traffic-signal burden, and presents up to three options to the user. Each route is returned in GeoJSON (RFC 7946), elevation and slope information are calculated, and Gemini produces a pre-run briefing based on the route. TMAP is used for POI search and place lookup.

This project is currently in Iteration 3. In addition to route planning, the app now supports saved-route organization, route sharing, public reviews, nearby running groups, community board posts, profile activity, and GPS-based run tracking so RunTime functions as both a route planner and a social training platform.

---

## 3. Target Customer

- **Urban Runners:** Runners who want to maintain a steady pace with fewer interruptions from traffic lights, pedestrian crossings, or steep inclines.
- **Travelers & Neighborhood Visitors:** Runners in unfamiliar areas who need a safe loop or point-to-point route starting from their current location.
- **Social Training Participants:** Users who want to share routes, join nearby running groups, participate in community discussions, and track training progress with others.

---

## 4. Scope Management

| In-Scope (Iteration 3) | In-Scope (Supporting Features) | Next Iterations Scope | Out-of-Scope |
| :--- | :--- | :--- | :--- |
| • Generate loop and point-to-point routes from start point, end point, and target distance | • Account management: sign-up, log-in, log-out, and Google sign-in | • Personalized route preference learning and auto-tuned scoring weights | • Preferred path selection (e.g., parks and greenways) |
| • Search for start and end points using TMAP POI search | • Save, rename, delete, and revisit routes on My Page | • Offline route viewing and local map caching | • Full turn-by-turn voice guidance and off-route navigation |
| • Generate an AI pre-run briefing using Gemini | • Share routes publicly, review shared routes, and browse route rankings | • More advanced running analytics and coaching insights | • Full route discovery marketplace or social feed monetization |
| • Score routes and show up to three recommendations | • Create and join running groups, view nearby crews, and chat in group discussions | • Voice guidance and real-time route navigation assistance | |
| • Elevation analysis, slope colors, and traffic-signal counting | • Post to the community board, filter posts, and manage personal activity | • Expanded route moderation and recommendation systems | |
| • Support Korean and English | • Run tracking with GPS/step-based metrics and route completion summaries | • Extended historical run dashboards | |
| • AI-powered route insight generation within the app, including briefing summaries, route recommendation explanations, and community-facing route descriptions | • AI-assisted language localization and contextual metadata generation for routes and posts | • Deeper AI coaching, personalization, and adaptive route suggestions | |

---

## 5. Competitive Landscape

| Feature | Standard Maps (Kakao/Naver) | Fitness Heatmaps (Garmin/NRC) | RunTime (Ours) |
| :--- | :---: | :---: | :---: |
| Loop routes starting and ending at the same point | X | O | **O** |
| Routes use walkable roads and paths | O | X | **O** |
| Avoidance of traffic signals and crossings | X | X | **O** |
| Elevation profile and elevation gain | X | Partial | **O** |
| Personalized LLM pace briefing | X | X | **O** |
| Shared running routes and community groups | X | Partial | **O** |

---

## 6. Functional Requirements

### 1. User Stories

The user stories follow the Connextra format (`As a <role>, I want to <capability>, so that <benefit>`) and cover the current product scope.

- **User 1 (Route Generation and Briefing):**  
  As a runner visiting an unfamiliar area, I want to generate a loop or point-to-point route for a target distance and receive a pre-run briefing, so that I can run smoothly at a steady pace.

- **User 2 (Place Search and Language Preference):**  
  As a local or international urban runner, I want to search for start and end points by place name and switch the app language between Korean and English, so that I can plan a run easily.

- **User 3 (Route Management: Save, Rename, and Delete):**  
  As a runner managing my routes, I want to save generated routes, give them names, and delete routes I no longer need, so that I can find routes I want to run again and keep my saved list organized.

- **User 4 (Account Management):**  
  As a runner, I want to sign up, log in with a password or Google account, and log out, so that my saved routes and community activity are linked to my account.

- **User 5 (Choosing Among Route Options):**  
  As a runner who wants a smooth run, I want to compare route options by distance, elevation gain, and number of traffic signals, so that I can choose the route that suits me.

- **User 6 (Run Tracking):**  
  As a runner training on a route, I want to start, pause, resume, and finish a run while the app tracks my distance, time, and location, so that I can record my training and review my session.

- **User 7 (Community, Groups, and Route Sharing):**  
  As a social runner, I want to share routes, review shared routes, join nearby running groups, and post to the community board, so that I can discover routes and train with other runners.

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
  * **And** “Continue with Google” logs in an existing user with the same email address. If no account uses that email address, it creates an account from the Google profile and logs the user in, without opening the sign-up page.
  * **And** tapping “Log out” and confirming clears the session. If the session expires, the app returns the user to the log-in page.

- **Acceptance 5 (for User 5 - Route Options):**
  * **Given** the user generates a route,
  * **When** the result screen opens,
  * **Then** the app shows up to three route options, each with its distance, elevation gain, and number of traffic signals. The highest-scoring option is marked “Recommended.”
  * **And** tapping an option updates the map, slope colors, elevation information, and briefing to match that route. Tapping “Save” saves the selected route.

- **Acceptance 6 (for User 6 - Run Tracking):**
  * **Given** the user starts a run from a route result or route detail screen,
  * **When** the app receives GPS and motion updates,
  * **Then** it records elapsed time, total distance, and the current location while allowing the user to pause or resume the run.
  * **And** when the user finishes the run, the app generates a route summary and stores the run under the user account.

- **Acceptance 7 (for User 7 - Community, Groups, and Route Sharing):**
  * **Given** a signed-in user opens a saved route or generated route,
  * **When** they choose to share it or post a review,
  * **Then** the route becomes available in the community route list and can be reviewed by other users.
  * **And** when the user creates a running group, posts to the board, or joins a nearby crew, the relevant item is visible in the community tabs and remains tied to the user’s account.

---

## 7. Non-functional Requirements

- **Response Latency:** Generating route options and LLM briefings should typically take no more than 10 seconds. In Seoul, generation takes 6–10 seconds using the local street network. Outside Seoul, the app retrieves map data from public map servers and enforces a maximum server timeout of 35 seconds. If the request times out, the app returns an appropriate fallback notice with HTTP 503.
- **Accuracy:** Generated loop routes must be within ±10% of the requested distance.
- **Reliability:** Routes must use only OpenStreetMap ways that pass the OSMnx walking filter. Route generation in Seoul must not depend on public map servers. If elevation lookup fails, the app must still return the route.
- **Security:** Passwords must never be stored on the device. Session tokens must be stored locally and revoked on log-out. Debug logs must not include authentication request bodies or tokens.
- **Privacy & Device Data:** The app may request location and motion permissions while generating a route or tracking a run. These permissions are used only for route generation, group proximity, and training summaries, and user activity must not be exposed outside the user’s authorized community context.

---

## 8. User Interface Requirements (Wireframe)

<img width="3024" height="3024" alt="IMG_4031" src="https://github.com/user-attachments/assets/1846972d-48cf-43e9-b044-907beccdaeb1" />

- **Home Input Page:** Location input and POI search, optional end point, distance slider or input field, and language toggle.
- **Log-in / Sign-up Pages:** Username and password fields with show/hide controls, sign-up validation messages, “Continue with Google” button, and language toggle.
- **Route Result Page:** Up to three route option boxes showing distance, elevation gain, and number of traffic signals; a map with slope-colored routes; distance summary; shortest-path notice; elevation information; and LLM pre-run briefing.
- **My Page:** List of saved routes, showing each route’s name or “start → end [distance]”; swipe-to-delete; route detail view with rename and delete options; and account menu with log-out.