# AI Collaboration Report – Iteration 2 (2026-10-10 ~ 2026-10-23)

Written by: Yewon Lee | Contributors: Yewon Lee, SoonYoung Park, Anton
Tools used: Claude Code (Yewon), ChatGPT 6 Luna (SoonYoung, Anton)

We looked at Yewon's Claude Code session and the AI notes in PRs #11, #12, #19, #23 and #24. PRs #8 and #9 don't have AI notes yet, so SoonYoung and Anton will add them. More prompts are on [Iteration 2 – Prompt Log](Iteration-2-–-Prompt-Log).

## 1. Where AI Was Used
- Account UI and app-server integration (`ui/auth/*`, `AuthViewModel.kt`, `ApiClient.kt`, PR #10, #15): Claude Code
- Scoring, elevation lookup, briefing with real numbers, route option boxes (`elevation.py`, `scoring.py`, `RouteResultScreen.kt`, PR #16): Claude Code
- Local Seoul street graph (`street_graph.py`, PR #17), route naming (#14), swipe to delete (#18), unit tests and coverage setup (#21), ground truth routes and evaluation command (#22): Claude Code
- Saved route name API and a code review of it (`views/routes.py`, PR #11): ChatGPT
- Traffic light counting (#12) and slope colors on the map (`RouteMap.kt`, #19): ChatGPT
- Planning and drafting auth and saved route API tests (`test_auth.py`, `test_routes.py`, PR #23, #24): ChatGPT
- We decided these ourselves: the score formula and weights, showing 3 options as boxes, the default route title, and the slope colors.

## 2. Prompt History
Korean prompts are copied as typed, with a translation in brackets.
- [Yewon] "account management UI를 추가하고 싶어. 로그인/회원가입/로그아웃 기능 구글 로그인도 추가할 거야. backend는 건들지 말고 오직 frontend만 건드려줘" [add log-in / sign-up / log-out and Google log-in, frontend only]
- [Yewon] "왜 overpass가 새 지역 요청을 거부하고 있는지 확인해" [check why Overpass refuses new areas]
- [SoonYoung] "I want to color the generated route using the slope calculated for each segment. Please help me update the Android map without changing the route-generation algorithm."
- [Anton] "I added name field to M2M UserSavedRoute model. Make me crud operation views so user can save route by name and change it."

## 3. What AI Did Well
- A backend test failed after #11 made `name` required. That's how we found out saving routes from the app was broken. Fixed in #14.
- It reproduced the OSMnx request and showed the public Overpass server was full. After #17, loading the map in Seoul takes 0.1~2s instead of 35~64s or failing.
- ChatGPT found duplicate save and route ID validation problems in Anton's views (#11).
- Tests went from 64 to 136 on the backend and from 1 to 34 on Android. Anton's tests (#23, #24) took `views/routes.py` from 78% to 100% coverage. We didn't measure time saved.

## 4. Hallucinations / Errors
- Claude Code said "build passed" after fixing the #10 merge conflict, but the build never ran (`gradlew` wasn't executable). The demo branch didn't compile because of a brace missing since #8. We found it while fixing #12 and fixed it in #13.
- Claude Code first said Overpass was "refusing" new areas because it got a 406. The 406 came from curl's default user agent. Running the real OSMnx request showed the server was just full.
- Claude Code blamed another process when the emulator switched apps. It was its own script pressing Back.
- ChatGPT suggested changing the Overpass URL. It didn't fix the route error (#12).

## 5. Prompt Revisions
- Before (#10): "커밋해줘" [commit it], right after Claude said the change worked.
- After (#17): "route 이제 잘 만들어져? 확인했어? 확인하면 커밋해" [do routes work now? did you check? commit after you check]
- After the "build passed" mistake, Claude had to generate a route in the app and show the result before committing.
- SoonYoung changed "how many traffic-light crossings" to "the number of traffic lights I actually encounter while running" (#12), so the count follows the route and not the directions text.

## 6. Manual Fixes and Why
- SoonYoung fixed a Python syntax error and took out a temporary log line by hand (#12). It was faster than asking again after reading the server error.
- Anton checked ChatGPT's code against our models and changed it before committing (#11), and adjusted the suggested route tests to fit our models before running them (#24).
- SoonYoung made the backend timeout longer only on their own machine for testing and didn't commit it (#19).
- Yewon didn't edit code by hand this time. When something was wrong, Yewon asked again, and read every commit message before committing.

## 7. Takeaway for Iteration 3
- Write AI notes when opening a PR, not later. Don't accept "it works" without seeing the output.
