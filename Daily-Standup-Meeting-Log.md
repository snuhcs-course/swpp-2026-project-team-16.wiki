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


## Log #3 : 2026-10-09 (Iteration 1 Review & Retrospective)
- **Date:** 2026-10-09
- **Attendees:** Soonyoung Park(PM), Yewon Lee, Anton
- **Goal:** Iteration 1 Review, Retrospective, and Planning for Iteration 2

- **Iteration 1 Review & Accomplishments:**
  * **End-to-End Working Prototype:** Successfully connected Android App with Django backend, enabling route generation, Gemini AI briefings, POI search, and route saving/deletion.
  * **Deliverables Completed:** Published all Wiki documentations (Design Doc, Requirements Spec, AI Collaboration Report), uploaded demo video to `iteration-1-demo` branch, and updated project schedule/README.

- **Retrospective & Lessons Learned:**
  * **Process Improvement (AI Collaboration Report):** Compiling PR numbers, commits, and prompt histories at the very end of the iteration required significant manual effort. Moving forward into Iteration 2, we will log AI usage and PR metadata **immediately after each task/PR is completed**.

- **Next Iteration (Iteration 2) Scope & Action Items:**
  * **Project & Feature Development:**
    * **Elevation API Integration:** Connect Open-Elevation API to parse slope and terrain data for generated routes.
    * **Traffic Signal Parsing:** Implement regex/OSM tag parsing for `crossing=traffic_signals` to calculate and display obstacle/signal counts.
    * **Map UI Connection:** Render actual polylines on the interactive Android map view.
  * **Documentation & Testing:**
    * Prepare initial **Testing Documentation** and begin writing unit/integration test suites alongside feature implementation.
    * Prepare **Midterm Presentation**.

- **Iteration2 Kickoff Meeting Date:** 2026-10-13


## Log #4 : 2026-10-13 (Iteration 2 Kickoff)
- **Date:** 2026-10-13
- **Attendees:** Yewon Lee(PM), Soonyoung Park, Anton
- **Goal:** Decide the Iteration 2 tasks, owners, and deadlines

* **Task Allocation & Deadlines:**
  * **Anton:** Fix loop generation error (10/15), backend route name change (10/14), account management backend - sign-up, log-in (10/14).
  * **Soonyoung:** Connect elevation data (10/15), connect traffic signal data (10/15), connect the data to the map UI (10/16).
  * **Yewon (PM):** Account management UI (10/14), account management front-back integration (10/15), scoring function and data-based LLM briefing (10/16), integration test, midterm presentation (10/19).
  * **Everyone:** Unit tests for their own parts and ground truth collection (10/17).

* **Key Decisions:**
  * **Elevation on the map:** Show slope by color (uphill red, flat yellow, downhill green).
  * **Scoring function:** Rank the 2-3 loop candidates with `score = w1 x elevation gain + w2 x traffic signals + w3 x distance error`. Weights stay fixed for now; in Iteration 3 the LLM adjusts them to the user's preference.
  * **Data-based LLM briefing:** Put the calculated numbers into the briefing (e.g. total climb 25m, 3 traffic lights, uphill from 2.1km).
  * **Testing:** Unit tests for each part (e.g. 3 signal nodes within 20m count as 1, an elevation list gives the right total climb). Integration test from the start point through loop generation, elevation/signal parsing, scoring, and briefing. Ground truth: count traffic lights and check elevation at a few places by hand or on a map, and compare with the system values.

* **Iteration 3 & 4 Preview:**
  * **Iteration 3:** Run tracking (GPS, background recording, run summary), offline route view, turn-by-turn voice guidance, route review (star rating, comment), LLM preference mapping (natural language to scoring weights), run history.
  * **Iteration 4:** Route sharing and explore, running group, off-route detection and return guidance, external pilot test (2-3 users) and bug fixes, feature freeze and deployment build.


## Log #5 : 2026-10-19 (Iteration 2 Mid Progress Check)
- **Date:** 2026-10-19
- **Attendees:** Yewon Lee(PM), Soonyoung Park, Anton
- **Goal:** Check progress against the kickoff plan

* **Progress Check:**
  * **Done:** Everything except testing and the data-to-map UI connection.
    * Elevation data (PR #8), traffic signal counting (PR #12)
    * Loop generation error fix, account backend - log-out and Google log-in (PR #9), route name (PR #11, app side PR #14)
    * Account management UI (PR #10), front-back integration (PR #15), scoring function and data-based briefing with 3 route options (PR #16)
  * **Added during the iteration:** Demo build fix (PR #13), local Seoul street graph because the public Overpass server was at capacity (PR #17), swipe-to-delete for saved routes (PR #18).
  * **Not done yet:** Connecting the data to the map UI (slope colors), unit/integration tests, and ground truth collection.

* **Next Steps (owners from the kickoff plan):**
  * **Soonyoung:** Connect the data to the map UI (slope colors).
  * **Yewon (PM):** Integration test, midterm presentation.
  * **Everyone:** Unit tests for their own parts and ground truth collection.



## Log #6 : 2026-10-27 (Iteration 3 Kickoff)
- **Date:** 2026-10-27
- **Attendees:** Anton(PM), Soonyoung Park, Yewon Lee
- **Goal:** Define Iteration 3 kickoff tasks, immediate action items before the next sync, and initial feature scope

* **Key Decisions & Progress Check:**
  * Agreed to change the initial application launch screen from the login screen directly to the "Generate Route" screen to streamline user onboarding. (Login will now only be required when attempting to save a route.)

* **Immediate Tasks (Target: By 10/30):**
  * **Yewon:** Change initial app screen from login to "Generate Route" screen.
  * **Anton:** Establish GitHub CI pipeline for automated testing.
  * **Soonyoung:** Fix bugs and logic issues in elevation and traffic signal counting.

* **Iteration 3 Planned Feature Scope (To be detailed in next meeting):**
  * Run tracking (GPS, background recording, run summary)
  * Offline route viewing
  * Turn-by-turn voice guidance
  * Route review system (star rating & comments)
  * LLM preference mapping (translating natural language into scoring weights)
  * Run history

* Next Sync: 2026-10-31 21:00


## Log #7 : 2026-10-31 (Iteration 3 Progress Sync & Task Allocation)
- **Date:** 2026-10-31
- **Attendees:** Soonyoung Park, Yewon Lee
- **Goal:** Assign specific Iteration 3 features to team members ahead of the 11/02 class check-in

* **Task Allocation (Before 11/02 Class):**
  - **Soonyoung:**
    * Run tracking (GPS, background recording, run summary)
    * Turn-by-turn voice guidance

  - **Yewon:**
    * Route review system (star rating & comments; to be connected to completed runs upon tracking integration)
    * LLM preference mapping (translating natural language into scoring weights)
    * Run history view
    * Route sharing and explore (enabling navigation on shared routes)
    * Running group features

* **Key Reminders & Next Steps:**
  * Upcoming Heuristic Evaluation scheduled for Wednesday (11/04).
  * A follow-up meeting will be held after the 11/02 class to review progress and plan subsequent tasks.


## Log #8 : 2026-11-09 (Iteration 4 Kickoff)
- **Date:** 2026-11-09
- **Attendees:** Yewon Lee(PM), Soonyoung Park
- **Goal:** Decide the Iteration 4 tasks, owners, and deadlines

* **Task Allocation:**
  * **Yewon (PM):**
    * **Off-route detection and return guidance:** Keep it simple. Show the original route and tell the runner that they are going the wrong way. The priority is accurate tracking of the current position.
    * **More use of the LLM:**
      * Ask users for their preferred running style.
      * Before a run, ask how the user wants to run.
      * After a run, report the gap between the actual run and the goal (with graphs).
      * Recommend the next run based on the last one (e.g. after a 5 km recovery run).
  * **Soonyoung:**
    * **Android version:** minSdk is currently 34, but the Galaxy S22 runs 33. Lower the value and update whatever depends on it.
    * **Park data and heatmap data:** Review the data and integrate it if it is usable; otherwise drop it.
  * **Anton:** CI/CD (by 11/10).

* **Iteration 4 Timeline:**
  * **By 11/10:** CI/CD.
  * **By 11/12:** External pilot test (2-3 users) and bug fixes, feature freeze, deployment build.
  * **11/15 (Sun) 10:00:** Mid-iteration meeting.

* **Other Feature Ideas (Yewon):**
  * Running calendar
  * Weather and fine dust briefing
  * Running group challenges
  * Push notifications
  * Rating-based personalization: adjust each user's weights from post-run star ratings (ML)
  * Private running groups (join with a password)
  * Friend requests or follow/following


## Log #9 : 2026-11-15 (Iteration 4 Mid Progress Check)
- **Date:** 2026-11-15
- **Attendees:** Yewon Lee(PM), Soonyoung Park
- **Goal:** Review issues found while testing and assign fixes before the release

* **Issues Found & Owners:**
  * **Soonyoung:**
    * **Natural language overrides the selected distance:** The distance in the goal text takes priority over the distance the user entered. Fix it and test with a variety of phrases.
    * **Pause:** Add pausing for stops such as waiting at a traffic light.
    * **Map size:** Adjust the size of the navigation map.
    * **Off-route warning does not clear:** After the runner returns to the route, the "follow the route" message stays on, even while they are running along the route.

* **Other Action Items:**
  * **AI report testing:** Test the post-run AI report over about a week, leaving enough time.
  * **Yewon (PM):** Move the backend to Render.
  * **Yewon (PM):** Register the app on ONE store (11/22).

* **Deadline:** Fixes by Monday (11/16).




## Log #10 : 2026-11-23 (Iteration 5 Kickoff)
- **Date:** 2026-11-23
- **Attendees:** Soonyoung Park(PM), Yewon Lee
- **Goal:** Check Iteration 5 tasks and deadlines


* **Iteration 5 (& After) Timeline:**
  * **11/25:** TA Meeting (User Analysis Discussion)
  * **By 11/29:** Beta testing plan, One store registration complete
  * **11/30:** Alpha testing (in-class)
  * **By 12/2:** Alpha/Beta slot sign-up due
  * **By 12/4:** iter5 documentation, UAT round 2 snapshot
  * **12/7 - 12/11:** Beta testing
  * **By 12/11:** Poster submission
  * **By 12/13:** Final submission, Release readiness report
  * **12/11:** Poster presentation


* **Task Allocation:**
  * **Soonyoung (PM):**
    * **Real-Time AI Coaching Implementation:** Per-Kilometer LLM Coaching -  Implement real-time LLM API calls at every 1 km interval, passing the user's current run metrics and workout plan to generate actionable form/pace advice for the upcoming segment.
  * **Yewon:**
    * **UAT Feedback & Bug Fixes:**
      * Route Generation Latency - Reduce the long loading time (~1 minute) during route generation.
      * Offline Run Save Issue - Fix the bug where run records fail to save and remain stuck on the "Save Failed" screen after toggling the network off and back on.
      * Auto-Pause Network Error - Fix the issue where the "Cannot connect to server" error message pops up alongside the "Create a loop route to starting point" button screen while in auto-pause mode.
      * Guest Mode Run Limit (Clarification) - Once a user completes a run while not logged in (Guest mode), subsequent test runs are blocked. (Note: Currently, guest users appear to be restricted to a single run, preventing further testing of the guest summary/login prompt flow without resetting app data).
      * Validation Message UX - Improve form validation UX for sign-up (duplicate nickname, missing required fields) by displaying pop-up alerts or auto-scrolling to the error message location.
      * Activity Goal Visualization - Update the weekly/monthly distance goal display from plain text (0km of 10km) to visual progress rings, ensuring Goal reached! appears upon completion.
      * Group Creation Error Handling: Display an explicit error message when group creation is blocked (currently fails silently without feedback).
      * Offline Error Messaging: Distinguish client-side network disconnection from server errors (display "Unstable internet connection" instead of "Server error" when Wi-Fi is turned off).


## Log #11 : 2026-11-28 (Iteration 5 Sync)

- **Date:** 2026-11-28
- **Attendees:** Soonyoung Park (PM), Yewon Lee
- **Goal:** Review Iteration 5 implementation, testing, and release preparation

### 1. Pedestrian Route Graph Update

A recent run showed that a route crossing the Han River directed the runner to the vehicle-only approach to Wonhyo Bridge.

- The OSM walking-graph generation was updated to exclude `trunk` and `trunk_link` roads. These tags identify major roads for vehicle traffic and the ramps connecting to them; excluding them should reduce the chance of selecting vehicle-only roads when a pedestrian route is available.
- Render currently uses a prebuilt Seoul road-graph file. **Yewon Lee** will regenerate the graph with `python manage.py build_street_graph --refresh` and update the graph file used by Render. This may require additional time and memory.

### 2. AI Feature Work and Run Check

- **Yewon Lee (11/28):** Continue implementing the AI-related changes. The plan should account for the runner’s goal and condition, such as prioritizing completion over a record, feeling tired, requesting a faster 1 km interval, or preferring a route along the Han River. Route-preference handling may involve `algorithm.py`.
- The team will also review how auto-pause handles stops at traffic lights and actual rest. A run should not be treated as uninterrupted if the runner stops without manually pausing.
- **Soonyoung Park (11/29):** Test the changes during an actual run and check the resulting run behavior and telemetry.

### 3. AI and UAT Validation

- The team will spend time Tuesday through Thursday (12/1–12/3) validating AI outputs and organizing UAT validation results.
- The work will include checking whether AI outputs are usable and whether the test cases and evaluation notes are clear.

### 4. Additional Improvement Backlog

The following items were discussed for further consideration. Owners and deadlines were not assigned during this meeting.

- Add a reminder 10 minutes before a group run.
- Notify group members when a group is deleted.
- Save an unsaved run on the device and upload it when the network returns. Currently, leaving the report screen or closing the app while offline may cause the run to be lost.
- Limit repeated login attempts.
- Preserve an in-progress run if Android closes the app while it is in the background. The current run path is held in memory and may be lost if the app process is terminated.
- Add password recovery.
- Add a user-blocking feature.

### 5. Beta Testing Plan

- The Beta Testing Plan has been added to the Wiki.
- **Yewon Lee** will review it.
- **Soonyoung Park** will submit it.

### 6. Alpha Testing Preparation

- The team will ask OneStore about the submission and review process.
- Tester invitations to `#testing-team16` are complete.
- **Soonyoung Park** will complete the scenario notes and additional questions in the testing sheet.
- If OneStore approval is still unavailable, **Soonyoung Park** will prepare APK installation instructions before Monday’s class.
- The team will check telemetry during alpha testing. **Soonyoung Park** plans to do another run on Sunday to verify it.

### 7. Final Demo and Documentation

Iteration 5 is the final iteration. The team will complete the demo video and final documentation by **12/3**, then review the materials together.

### 8. Beta Tester Recruitment

- **Soonyoung Park:** 2 testers recruited.
- **Yewon Lee:** 1–2 testers expected; approximately one additional tester is still needed.
- Soonyoung will also join a group run to help test the group-running flow.



## Log #12: 2026-12-04 (Iteration 5 Review + Post iteration)

- **Date:** 2026-12-04
- **Attendees:** Soonyoung Park (PM), Yewon Lee
- **Goal:** Prepare the beta test, review account and telemetry issues, and assign final Iteration 5 tasks

### 1. Beta Testing Preparation

- Invite testers to the KakaoTalk open chat on **12/6**. Use the chat for beta notices, questions, and feedback.
- Prepare a Google Form for the post-test survey.
- The tester notice will explain how to install the app through OneStore or the APK. If APK installation is blocked by Android security settings, include instructions for the relevant setting.
- Ask testers to allow usage-statistics sharing on the app’s first screen so the team can collect opt-in telemetry.
- Ask each tester to use RunTime for at least one run between **12/7 and 12/11**.
- Set the survey deadline to **12/11 at 20:00**.
- Ask testers to report issues that prevent them from using the app, such as being unable to access the app or server, in the open chat. They can also share other feedback in the chat as it comes up or include it in the survey.

### 2. Account and Telemetry Dashboard Access

- The current sign-up flow requires a name, email, and password; nickname is optional. Name uniqueness can prevent people with the same name from registering, even when they use different email addresses.
- The team discussed using email as the login identifier instead of requiring a unique name.
- The telemetry dashboard requires a Runtime username and password for staff access. Accounts created through Google sign-in do not have a password set, and the Runtime username may not be remembered.
- **Yewon Lee (12/4):** Update login to use email and address staff account access for the telemetry dashboard.

### 3. AI Coaching Tuning and Revalidation

- **Soonyoung Park (12/5):** Tune AI coaching to prevent pace-conversion errors and ensure the coaching uses available uphill information. Since the app already announces the exact pace at each kilometre, AI coaching should focus on how the runner’s pace compares with the goal rather than repeating exact pace values.
- **Soonyoung Park and Yewon Lee (during beta week):** Revalidate AI briefing and coaching after tuning, then compare the results with the previous validation.

### 4. Beta Build and Tester Communications

- Prepare the beta build and upload it to the testing channel by **12/6 at 23:59**.
- **Soonyoung Park (12/5):** Prepare the open-chat announcement, installation instructions, and satisfaction survey. Share the beta-testing information in the testing channel as well.

### 5. Final Submission

- Submit the poster by **12/11**.