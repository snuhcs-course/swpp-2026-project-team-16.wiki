# AI Collaboration Report – Iteration 2 (2026-10-10 ~ 2026-10-21)

**Written by:** Yewon Lee | **Contributors:** Yewon Lee, SoonYoung Park, Anton
**Tools used:** Claude Code (Yewon), ChatGPT 6 Luna (SoonYoung, Anton)

Sources: Yewon's Claude Code session, and the AI notes in PRs #11, #12, #19. PRs #8 and #9 have no AI notes yet (to be added by their authors). Full prompt log: [Iteration 2 – Prompt Log](Iteration-2-–-Prompt-Log).

## 1. Where AI Was Used
- Account UI and integration: `ui/auth/*`, `AuthViewModel.kt`, `ApiClient.kt` (PRs #10, #15): Claude Code
- Scoring, elevation, data-based briefing, route options: `api/route_algorithm/elevation.py`, `scoring.py`, `RouteResultScreen.kt` (PR #16): Claude Code
- Local Seoul street graph: `api/route_algorithm/street_graph.py` (PR #17); route naming (#14), swipe-to-delete (#18), unit tests and coverage (#21): Claude Code
- Saved-route name API and code review: `api/views/routes.py` (PR #11): ChatGPT
- Traffic signal counting (PR #12) and slope colors on the map, `RouteMap.kt` (PR #19): ChatGPT
- Not used: the scoring formula and fixed weights (team plan), the option-box design, the default route title, and the slope color rules were decided by the team.

## 2. Prompt History (verbatim; English translation in brackets)
- [Yewon, 10-15] "account management UI를 추가하고 싶어. 로그인/회원가입/로그아웃 기능 구글 로그인도 추가할 거야. backend는 건들지 말고 오직 frontend만 건드려줘" [Add account UI: log-in/sign-up/log-out, Google too. Frontend only.]
- [Yewon, 10-18] "왜 overpass가 새 지역 요청을 거부하고 있는지 확인해" [Check why Overpass refuses new areas.]
- [SoonYoung, 10-20] "I want to color the generated route using the slope calculated for each segment. Please help me update the Android map without changing the route-generation algorithm."
- [Anton, 10-15] "I added name field to M2M UserSavedRoute model. Make me crud operation views so user can save route by name and change it."

## 3. What AI Did Well
- Found that saving routes from the app was broken after `name` became required (#11), from a failing backend test; fixed in #14.
- Reproduced the OSMnx request and found the public Overpass server was at capacity; the local graph (#17) cut map loading in Seoul from 35–64s (or failure) to about 0.1–2s.
- Found duplicate-save and route-ID validation issues in Anton's saved-route views (#11).
- Backend tests grew from 64 to 103, Android unit tests from 1 to 34. Time saved was not measured.

## 4. Hallucinations / Errors
- **"Build passed" that never ran (Claude Code):** after resolving the #10 merge conflict it reported a passing build, but `gradlew` had no execute permission, so nothing ran. The demo branch did not compile (missing brace since #8). Caught when it built with `sh gradlew` for #12; fixed in #13. Cost: a broken demo branch for about a day.
- **Wrong cause for Overpass failures (Claude Code):** it said Overpass was "refusing" new areas because of a `406`, which came from curl's default user agent. Caught when the OSMnx request was reproduced and returned "at capacity".
- **Wrong cause for the emulator switching apps (Claude Code):** it blamed another process; its own UI script had pressed Back.
- **Ineffective fix (ChatGPT):** changing the Overpass URL did not fix the route error (#12).

## 5. Prompt Revisions
- Before (PR #10, early in the iteration): "커밋해줘" [Commit it], given right after the assistant reported that its change worked.
- After (PR #17): "route 이제 잘 만들어져? 확인했어? 확인하면 커밋해" [Are routes generated properly now? Did you check? Commit once you've checked.]
- Why it worked: the assistant had to generate a route in the app and show the result before committing, instead of relying on its own report (see the "build passed" error above).
- SoonYoung's revision in #12 (from "how many traffic-light crossings" to "the number of traffic lights I actually encounter while running") made the count follow the route instead of the directions text.

## 6. Manual Fixes and Why
- SoonYoung fixed a Python syntax error and removed a temporary log line by hand (#12): faster than prompting again after reading the server error.
- Anton checked ChatGPT's suggestions against the existing models and adapted them before committing (#11).
- SoonYoung kept a longer backend timeout local only and did not commit it (#19).
- Yewon made no hand edits this iteration; corrections were made by re-prompting, and every commit message was reviewed before committing.

## 7. Takeaway for Iteration 3
- Add AI notes to every PR when it is opened, and do not accept "it works" without seeing the command output.
