# AI Collaboration Report: Iteration 1 (2026-09-28 ~ 2026-10-09)

**Written by:** Soonyoung Park | **Contributors:** Yewon Lee, Anton

**Tools used:** Claude Code (Agent), ChatGPT (GPT-4o), GitHub Copilot

---

## 1. Where AI Was Used
- **Refactoring & Screen Architecture:** Split single `MainActivity.kt` into separate screen files, ViewModels, and repositories, establishing white theme UI (`android_app/app/src/main/` in PR #4).
- **Backend Mocking & Testing:** Created mock server setup and generated offline unit tests using a fake street grid and HTTP mock responses (`backend/api/` in PR #1).
- **Infrastructure & Network Integration:** Integrated Retrofit/OkHttp networking, DataStore token storage, and investigated Android 17 network permissions (`android_app/app/src/main/AndroidManifest.xml` in PR #4).
- **LLM Briefing & TMAP Integration:** Implemented Gemini (`gemini-3.1-flash-lite`) briefings, TMAP POI search API, and environment setup (`.env.example` in PR #5).
- **Deliberately NOT Used:** Core OSM-based routing algorithm logic (`backend/api/` in PR #5), choice of map API (TMAP over Kakao), LLM model selection, and bilingual UI decisions.

---

## 2. Prompt History
- **[Yewon Lee]** *"Login says cannot reach the server in Android Studio."*
- **[Anton]** *"What should I configure in my Django project to make it ready for production?"*
- **[Anton]** *"What approaches could I use to find a route on a map?"*
- **[Yewon Lee]** *"Before changing any code, collect evidence (logs, network checks, documentation) for this issue."*

---

## 3. What AI Did Well
- **Automated Bug Catching via Emulator Integration:** AI built the app, ran it on an emulator, and analyzed UI dumps/screenshots. This caught real integration issues without manual checking (~4 hours saved):
  - Fixed a crash in `My Page` (`android_app/app/src/main/` in PR #4) when a parallel request failed.
  - Resolved UI overflow where search results pushed the `Generate` button off the screen during UI skeleton review fixes (PR #3).
  - Identified persistent server 500/503 errors during initial map server data loading and reloading (PR #1 & PR #5).
- **Root Cause Analysis:** Diagnosed that Android 17 blocks app access to private network addresses without `ACCESS_LOCAL_NETWORK`, correctly adding the permission to `AndroidManifest.xml` in PR #4 for debug builds.
- **Test Generation:** Rapidly generated 75 offline backend unit tests in `backend/api/` (PR #1) using fake street grids and mock HTTP responses.

---

## 4. Hallucinations / Errors
- **Overlapping Route Misinterpretation:** The AI asserted that route segments drawn on Canvas were "overlapping" in `android_app/app/` without inspecting the visual layout closely.
  - *How caught:* Caught by team review of the emulator screenshot in PR #4.
  - *Cost:* ~20 minutes to re-verify and point out the error.
- **Dropped Algorithm Explanation:** When integrating the OSM route algorithm in PR #5, AI dropped the algorithm's built-in explanation for the "shortest path" (`is_shortest_path`) fallback scenario, returning 2.49 km for a 1 km request without explanation.
  - *How caught:* Noticeable during end-to-end testing when unexpected output length appeared without a user message.
  - *Cost:* ~30 minutes to debug and re-add a visible notice in PR #4 / PR #5.

---

## 5. Prompt Revisions
- **Before:** *"Fix the login connection error in Android Studio."*
- **After:** *"Collect evidence first (logs, emulator shell network check, docs) before changing any code."*
- **Why it worked:** Forcing the AI to gather evidence stopped it from making blind code modifications, leading directly to discovering the missing `ACCESS_LOCAL_NETWORK` permission in Android 17 (`AndroidManifest.xml` in PR #4).

---

## 6. Manual Fixes and Why
- **Route Logic & Parameter Constraints (`backend/api/` in PR #5):** Stopped AI when it attempted to add a straight-line distance check to the route logic. The core routing algorithm belonged to teammates, so we restricted the AI to only accept the new parameter and rewrote the logic by hand.
- **Git Commit Control:** AI initially attempted to commit changes automatically without permission. We halted automatic commits and reviewed/committed changes manually to maintain codebase ownership.
- **Notice Implementation for Shortest Path (`android_app/app/` in PR #4 & PR #5):** Manually re-inserted user-facing notification UI logic when the routing algorithm falls back to `is_shortest_path`.

---

## 7. Takeaway for Iteration 2
- Store session rules in the agent's persistent memory prior to starting work.
- Always require a step-by-step plan or option comparison before allowing the AI to edit code across multiple files.