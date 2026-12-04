# AI Collaboration Report – Iteration 5

**Written by:** SoonYoung Park  
**Tool:** ChatGPT. Gemini was the app's LLM provider for live coaching; TMAP was a routing API, not an AI coding tool.

## 1. Where AI Was Used

ChatGPT assisted with implementation and tests for live running coaching, route generation, voice guidance, and telemetry. Work is traceable through PR #100 and the files listed below. The team decided the product behavior and reviewed the changes and test results.

- **Live coaching:** Backend `backend/api/services/live_run_coach.py:1–200`; Android `RunViewModel.kt:344–353`. ChatGPT added a per-kilometer Gemini request with split history, plan, next target, and nearby hill context. The normal kilometer summary and pace alerts remained rule-based; a failed AI request does not block them. Tests are in `backend/api/tests/test_live_run_coach.py:34–119`.
- **Route generation:** PR #100 added the 0.5 km minimum, candidate regeneration with a `variation` value, and a road-segment reuse penalty to the then-current OSM walking-graph algorithm. The historical implementation is documented in PR #100. In the current snapshot, `backend/api/route_algorithm/algorithm.py:1,177–289` uses TMAP pedestrian routing; the OSM graph filter remains in `street_graph.py:20–72`, with tests in `test_street_graph.py:48–147`. Route construction and telemetry did not use an LLM.
- **Voice and route input:** Android replaced spoken “띵동” with a tone (`RunTrackingService.kt:123–167,558`) and updated the focused pace-section example (`RouteInputScreen.kt:385–405`).
- **Telemetry:** Backend `backend/api/views/telemetry.py:27–30,100–172`; Android `RunViewModel.kt:344–353`. ChatGPT added live-coaching usage/latency, app-session events, and coarse crash/ANR reporting to the opt-in telemetry flow. Backend tests are in `backend/api/tests/test_telemetry.py`.

## 2. Prompt History

The linked [Iteration 5 Prompt Log](AI-Collaboration-Prompt-Log-Iteration-5) preserves substantive prompts available from conversation in Korean.

## 3. What AI Did Well

- Implemented the accepted per-kilometer coaching flow across Django and Android, with backend input validation/rate limiting and Android tests for milestone requests. Evidence: `live_run_coach.py`, `RunViewModel.kt`; 9 targeted backend tests and Android unit tests/APK build passed. Fifteen synthetic responses were reviewed manually.
- Implemented the 0.5 km validation, route regeneration, and graph-based reuse penalty for PR #100. Evidence: PR #100 and `algorithm.py`; 35 targeted backend tests and Android tests/build/Gradle Sync passed.
- Added route geometry handling and waypoint-connection coverage (47 backend tests), then integrated TMAP pedestrian routing with provider error handling (57 targeted backend tests and a local-backend emulator route check).
- Added telemetry dashboard and event coverage. Eight targeted telemetry tests and Android unit tests/APK build passed.

## 4. Hallucinations, Errors, and How We Caught Them

- **Incorrect claim about PR #100:** ChatGPT later claimed the road-reuse penalty had not been implemented. SoonYoung pointed to the PR's Changes text and asked for another check. Reviewing the graph-based backend code confirmed `connect(..., reuse_penalty=10.0)`, used-edge costs, and tests for avoiding reused segments/reversals. The later TMAP migration replaced that graph-connection path, so the penalty is not present in the current TMAP implementation. The correction required an extra code-history review.
- **Test race:** A timed-out route-generation worker could continue and affect a later test's mocked LLM call count. The failing test exposed it; ChatGPT updated the test cleanup/worker handling. The 66 targeted backend tests and Android unit tests/APK build then passed.
- **LLM reliability:** A synthetic live-coaching request timed out at a 20-second preview timeout. The preview was rerun with a 30-second timeout. This was a validation-run timeout; it is not evidence that production requests always complete within that duration.

## 5. Prompt Revisions

The route-road request became more precise after the initial bridge-focused report. **Before:** “원효대교를 건널 수 밖에 없는 루트로 만들어서 경로 안내를 받았는데, 사람이 가는 길로 안내를 하지 않고 차가 가는길로 안내를 해” **After:** "원효대교 뿐만이 아니라 모든 한강 다리에 대해서 고려를 해봐" This clarified that the desired behavior was a general OSM road-class filter, not a bridge-specific exception. The implementation excluded `trunk` roads and added a test for that filter.

The routing approach also changed over the iteration: PR #100 penalized reused OSM graph segments; a later decision selected TMAP pedestrian routing for route legs. This was an architectural change, not a prompt tweak. It means the old graph penalty must not be claimed as active in the current TMAP route generator.

## 6. What We Fixed by Hand and Why

- SoonYoung and the team selected requirements, checked test output, reviewed synthetic coaching responses, configured/obtained external API access, and performed the local-backend emulator route check. These are human decisions and verification.
- For synthetic coaching preview only, the timeout was increased from 20 to 30 seconds after a preview call timed out. The current notes do not identify a user-authored source-code rewrite separate from ChatGPT's implementation.

## 7. Takeaway

We will keep exact prompts and human edits with each PR, and verify behavior against the merged code after provider or routing architecture changes. We will also distinguish test-preview settings from production settings.
