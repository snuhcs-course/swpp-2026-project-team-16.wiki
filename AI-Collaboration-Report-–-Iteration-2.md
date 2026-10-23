# AI Collaboration Report – Iteration 2 (2026-10-10 to 2026-10-23)

**Written by:** Yewon Lee  
**Contributors:** Yewon Lee, SoonYoung Park, Anton

**Tools used:** Claude Code (Yewon Lee); ChatGPT 6 Luna (SoonYoung Park, Anton)

Additional prompts are available in the [Iteration 2 – Prompt Log](Iteration-2-–-Prompt-Log).

## 1. Where AI Was Used

- **Account UI and app-server integration** (`ui/auth/*`, `AuthViewModel.kt`, `ApiClient.kt`; PRs #10 and #15): Claude Code
- **Route scoring, elevation lookup, briefings with measured values, and route option boxes** (`elevation.py`, `scoring.py`, `RouteResultScreen.kt`; PR #16): Claude Code
- **Local Seoul street graph** (`street_graph.py`, PR #17), route naming (PR #14), swipe-to-delete (PR #18), unit tests and coverage setup (PR #21), and ground-truth routes and evaluation command (PR #22): Claude Code
- **Saved-route name API and code review** (`views/routes.py`, PR #11): ChatGPT
- **Traffic signal counting** (PR #12) and slope colors on the map (`RouteMap.kt`, PR #19): ChatGPT
- **Planning and drafting tests for the authentication and saved-route APIs** (`test_auth.py`, `test_routes.py`; PRs #23 and #24): ChatGPT
- **Decisions made by the team:** The scoring formula and weights, displaying the three route options as boxes, the default route title, and the slope colors.

## 2. Prompt History

Korean prompts are shown as originally written, with English translations in brackets.

- **[Yewon]** “account management UI를 추가하고 싶어. 로그인/회원가입/로그아웃 기능 구글 로그인도 추가할 거야. backend는 건들지 말고 오직 frontend만 건드려줘”  
  [Add an account management UI with log-in, sign-up, log-out, and Google sign-in. Do not change the backend; make changes only to the frontend.]
- **[Yewon]** “왜 overpass가 새 지역 요청을 거부하고 있는지 확인해”  
  [Check why Overpass is refusing requests for new areas.]
- **[SoonYoung]** “I want to color the generated route using the slope calculated for each segment. Please help me update the Android map without changing the route-generation algorithm.”
- **[Anton]** “I added name field to M2M UserSavedRoute model. Make me crud operation views so user can save route by name and change it.”  
  [I added a name field to the M2M UserSavedRoute model. Create CRUD views so users can save routes with a name and change it.]

## 3. What AI Did Well

- A backend test failed after PR #11 made `name` a required field. This revealed that saving routes from the app was broken. The issue was fixed in PR #14.
- AI reproduced the OSMnx request and identified that the public Overpass server was at capacity. After PR #17, loading the map in Seoul took 0.1–2 seconds, down from 35–64 seconds or a failed request.
- ChatGPT identified duplicate-save and route ID validation issues in Anton’s views (PR #11).
- The number of tests increased from 64 to 136 on the backend and from 1 to 34 on Android. Anton’s tests (PRs #23 and #24) increased coverage for `views/routes.py` from 78% to 100%. We did not measure the time saved.

## 4. Hallucinations and Errors

- Claude Code said “build passed” after resolving the merge conflict in PR #10, but the build had not run because `gradlew` was not executable. The demo branch also failed to compile because of a missing brace introduced in PR #8. We found and fixed the issue while working on PR #12; the fix was committed in PR #13.
- Claude Code initially said Overpass was “refusing” requests for new areas because it had returned a 406 error. The 406 was caused by curl’s default user agent. Running the actual OSMnx request showed that the server was at capacity.
- Claude Code blamed another process when the emulator switched apps. Its own script had pressed Back.
- ChatGPT suggested changing the Overpass URL, but that did not fix the route error (PR #12).

## 5. Prompt Revisions

- **Before (PR #10):** “커밋해줘” [Commit it], sent immediately after Claude said the change worked.
- **After (PR #17):** “route 이제 잘 만들어져? 확인했어? 확인하면 커밋해” [Do the routes work now? Did you check? Commit after you check.]
- After the “build passed” mistake, Claude had to generate a route in the app and show the result before committing.
- SoonYoung changed the request from “how many traffic-light crossings” to “the number of traffic lights I actually encounter while running” (PR #12), clarifying that the count should follow the route rather than the directions text.

## 6. Manual Fixes and Why

- SoonYoung fixed a Python syntax error and removed a temporary log line by hand (PR #12). After reading the server error, making the fix directly was faster than asking AI to try again.
- Anton checked ChatGPT’s code against the project’s models and made changes before committing (PR #11). He also adapted the suggested route tests to fit the models before running them (PR #24).
- SoonYoung increased the backend timeout locally for testing but did not commit the change (PR #19).
- When something went wrong, Yewon asked AI to try again and reviewed every commit message before committing.

## 7. Takeaway for Iteration 3

- Record AI usage and decisions when opening a PR, rather than documenting them later.
- Do not accept “it works” without checking the output.