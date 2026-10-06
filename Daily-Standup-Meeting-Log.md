# Daily Standup Meeting Log

## Meeting Log Template
- **Date:** YYYY-MM-DD
- **Attendees:** A(PM), B, C
- **Discussion Points:**
  - Progress check
  - Blocker
  - Task allocation
- **Individual Progress:**
  - **A (PM):**
  - **B**
  - **C**

## Log #1 : 2026-09-30 (Iteration 1 Kickoff)
- **Date:** 2026-09-30
- **Attendees:** Soonyoung Park(PM), Yewon Lee, Anton
- **Goal:** Sync on Iteration 1 task and workflows

* **Key Architecture & Tech Stack Decisions:**
  * **Backend Framework:** Transitioned from FastAPI to **Django** (by Anton) for built-in User/Route Database management, and scalable API structures.
  * **Updated Iteration 1 MVP Scope:**
    * **In-Scope (Iter 1):** Route generation (Start point, Distance), LLM briefing, User-based Route Save/Store, Route Delete.
    * **Next Iterations Scope:** Elevation parsing based on user input, Route sharing, User profile pages, Route reviews, Signal count management, Offline job.
    * **Out-of-Scope:** Real-time GPS tracking, Preferred path routing (parks, etc.).

* **Updated Iteration 1 Development Timeline:**
  * **By 10/01:** Anton decide Route DB schema & JSON structure $\rightarrow$ Team review & feedback.
  * **By 10/01:** Soonyoung (PM) create base Android UI skeleton $\rightarrow$ Pass to Yewon.
  * **By 10/02:** Anton create Django Mock Server.
  * **By 10/05:** Yewon complete working Android App integration with Django Mock Server.
  * **By 10/07:** Integrate AI/LLM route generation algorithm into Django server ahead of TA Check-in.

* **Individual Action Items:**
  * **Soonyoung (PM):** Update Requirements Spec & other documents on Wiki (reflect Django & revised scope), build Android Base UI Skeleton by 10/1.
  * **Anton:** Define DB schema/JSON structure by 10/1, build Django Mock Server by 10/2.
  * **Yewon:** Receive UI Skeleton (10/1), connect Android App to Django Mock Server by 10/5.

## Log #2 : 2026-10-04 (Iteration 1 Mid Progress Sync)
- **Date:** 2026-10-04
- **Attendees:** Soonyoung Park(PM), Yewon Lee, Anton
- **Goal:** Progress check and task alignment for Integration and Algorithm implementation

* **Progress Check & Discussion Points:**
  * **Django Mock Server:** Anton shared the Mock Server progress. Yewon provided review feedback, and the Mock Server setup is now finalized.
  * **Android UI Skeleton:** Soonyoung presented the base UI skeleton. Yewon provided review feedback. (Updates will be applied as soon as Soonyoung's laptop repair is completed.)

* **Task Allocation & Next Steps:**
  * **Yewon:** Work on Android-Backend integration using Anton's Mock Server.
  * **Anton:** Implement a simple working path-generation algorithm on the backend for immediate testing and demo execution.
  * **Soonyoung (PM):** Apply UI review feedback, update several Documentations on Wiki, and design a advanced path-generation algorithm for future (iterations).