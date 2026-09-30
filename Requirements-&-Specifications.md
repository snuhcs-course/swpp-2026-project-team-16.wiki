# Requirements & Specifications

## 1. Document Revision History
| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v0.1.0 | 2026-09-29 | Initial draft for Iteration 1 | SoonYoung Park |
| v0.1.1 | 2026-09-30 | Scope Management Changes | SoonYoung Park |

---

## 2. Project Abstract
RunTime is an AI-driven loop running route generator for urban runners. Standard navigation tools often fail to create returning loop routes and prioritize main roads with frequent traffic lights, while fitness heatmaps ignore micro-conditions. RunTime solves this by pragmatic hybrid pipeline: combining geometric waypoint sampling with commercial pedestrian routing APIs for guaranteed returning loops (within ±10% distance error), parsing elevation profiles and traffic signals via Open-Elevation and OpenStreetMap data, and utilizing LLMs to evaluate routes against natural-language user preferences and deliver personalized pace strategies.

---

## 3. Target Customer
* **Urban Runners:** Runners who want to maintain a consistent pace without frequent stops from traffic lights, pedestrian crossings, or steep inclines.
* **Travelers & Neighborhood Visitors:** Runners in unfamiliar areas who need safe, returning running routes starting directly from their current location.

---

## 4. Scope Management
| In-Scope (Iteration 1 MVP) | Next Iterations Scope | Out-of-Scope |
| :--- | :--- | :--- |
| • Route generation based on user input (start point, target distance) | • Elevation parsing based on user input | • Real-time GPS tracking during workout |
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



---

## 7. Non-functional Requirements
* **Response Latency:** Candidate route generation, including elevation/signal parsing and LLM briefing, must complete within 10 seconds.
* **Accuracy:** Generated loop routes must stay within a ±10% margin of error relative to the user-requested distance.
* **Reliability:** Commercial routing APIs combined with geometric waypoint fallback must guarantee 100% real-world walkable paths.

---

## 8. User Interface Requirements (Wireframe)
*(To be updated with Figma or hand-drawn UI transition wireframes)*
* **Home Input Page:** Location drop, distance slider/input, preference tags.
* **Route Result Page:** Map view displaying loop coordinates, elevation chart, signal count summary, and LLM pace briefing box.