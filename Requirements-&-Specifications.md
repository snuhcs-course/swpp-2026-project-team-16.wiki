# Requirements & Specifications

## 1. Document Revision History
| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v0.1.0 | 2026-09-29 | Initial draft for Iteration 1 | SoonYoung Park |
| v0.1.1 | 2026-09-30 | Scope Management Changes & Functional Requirements Part | SoonYoung Park |
| v0.1.2 | 2026-10-06 | Updated backend stack (Django), routing module (TMAP Pedestrian API), and GeoJSON standard alignment | SoonYoung Park |

---

## 2. Project Abstract
RunTime is an AI-driven loop running route generator for urban runners. Standard navigation tools often fail to create returning loop routes and prioritize main roads with frequent traffic lights, while fitness heatmaps ignore micro-conditions. RunTime solves this via a pragmatic hybrid pipeline: combining geometric waypoint sampling with commercial pedestrian routing APIs (TMAP Pedestrian API) for guaranteed returning loops (within ±10% distance error), parsing elevation profiles and traffic signals via Open-Elevation and OpenStreetMap data, outputting geometry in GeoJSON (RFC 7946) standard, and utilizing LLMs to evaluate routes against natural-language user preferences to deliver personalized pace strategies.

---

## 3. Target Customer
* **Urban Runners:** Runners who want to maintain a consistent pace without frequent stops from traffic lights, pedestrian crossings, or steep inclines.
* **Travelers & Neighborhood Visitors:** Runners in unfamiliar areas who need safe, returning running routes starting directly from their current location.

---

## 4. Scope Management
| In-Scope (Iteration 1 MVP) | Next Iterations Scope | Out-of-Scope |
| :--- | :--- | :--- |
| • Loop route generation based on user input (start point, target distance) | • Elevation parsing based on user input | • Real-time GPS tracking during workout |
| • AI LLM briefing about generated route | • Route sharing with other users | • Preferred path selection (e.g., parks, greenways) |
| • Ability to save & store routes per user in app | • User profile & history pages | |
| • Ability to delete saved routes | • Writing reviews for saved/community routes | |
| | • Signal count management | |
| | • Offline job support | |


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

* **User 1 (Loop Route Generation with Briefing):**
  As a traveling runner who is unfamiliar with local routes, I want to request a flat loop route of my target distance with a pacing guide, so that I can complete a smooth run at a steady pace without exhausting myself on unexpected hills.

* **User 2 (Preference-based Route Request):**
  As an urban runner who wants a steady pace, I want to request a loop route of my target distance with preferences, so that I can run from my location without stopping at traffic signals or facing steep climbs.

* **User 3 (Route Management - Save & Delete):**
  As a runner managing my routes, I want to save a generated route to my personal list and delete routes that I no longer need, so that I can easily run good routes again and keep my saved list clean.


---

### 2. User Acceptance Criteria

* **Acceptance 1 (for User 1 & 2 - Route Generation & Briefing):**
  * **Given** the user sets their current location and inputs a target distance (e.g., 5km or 10km),
  * **When** the user taps the "Generate" button,
  * **Then** the app displays a loop route starting and ending at the current location within a +-10% distance margin, along with a pace briefing describing segment-by-segment guidance.

* **Acceptance 2 (for User 3 - Route Save & Delete Management):**
  * **Given** the user is viewing a generated route,
  * **When** the user taps the "Save" button,
  * **Then** the route is stored in their saved route list.
  * **Given** the user is viewing their list of saved routes,
  * **When** the user selects a route and taps "Delete",
  * **Then** the route is removed from the saved list.

---

## 7. Non-functional Requirements
* **Response Latency:** Candidate route generation, including TMAP pedestrian routing and LLM briefing, must complete within 10 seconds.
* **Accuracy:** Generated loop routes must stay within a ±10% margin of error relative to the user-requested distance.
* **Reliability:** TMAP Pedestrian Routing API combined with geometric waypoint fallback must guarantee 100% real-world walkable paths.

---

## 8. User Interface Requirements (Wireframe)

<img width="3024" height="4032" alt="IMG_4031" src="https://github.com/user-attachments/assets/1846972d-48cf-43e9-b044-907beccdaeb1" />


* **Home Input Page:** Location drop, distance slider/input, preference tags.
* **Route Result Page:** Map view displaying loop coordinates, elevation chart, signal count summary, and LLM pace briefing box.