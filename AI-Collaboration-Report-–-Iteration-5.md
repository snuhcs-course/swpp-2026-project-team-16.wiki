# AI Collaboration Report – Iteration 5

**Tools used:** ChatGPT (SoonYoung Park), for the implementation and review work summarized below. This report is based on the supplied PR notes; exact original prompts were not retained.

## 1. Where AI was used

ChatGPT supported implementation, tests, and documentation for live AI coaching, pedestrian route generation, route regeneration, voice guidance, and telemetry. The team selected the product behavior, constraints, and acceptance decisions, then reviewed code and test results before merging.

- **Per-kilometer AI coaching:** Added a backend Gemini request using completed split paces, the running plan, the next pace target, and nearby uphill information. The ordinary kilometer announcement remains rule-based and speaks immediately; the AI cue is requested asynchronously.
- **Route generation and refinement:** Added a 0.5 km minimum, route regeneration through waypoint-angle variation, and—while route generation used the local OSM walking graph—a road-segment reuse penalty and avoidance of immediate reversals when an alternative existed.
- **Pedestrian routing migration:** Replaced local graph route construction with TMAP Pedestrian API requests while keeping the existing route planning flow and app-facing response format.
- **Run voice and route UI:** Excluded `trunk` roads from the OSM walking-graph filter in the graph-based version, replaced spoken “띵동” with a short tone, and changed when the pace-section example appears. Fixed a backend test race caused by a timed-out route-generation worker.
- **Telemetry:** Added live-coaching usage and latency, app-session events, generic crash events, and supported Android ANR reporting to the consent-based telemetry flow and staff dashboard.

## 2. Prompt history and implementation record

The entries below summarize the supplied “What I decided,” “What ChatGPT did,” and “What I checked” notes. They paraphrase the work rather than presenting reconstructed prompts as direct quotations.

### SoonYoung Park (ChatGPT)

#### Live AI coaching

- **What I decided:** Request one coaching cue after each completed kilometer through the existing Gemini provider. Send split history, the plan, the upcoming pace target, and nearby hills. Speak the regular kilometer summary immediately and append the AI cue asynchronously. Skip the AI cue on failure. Review synthetic scenarios manually rather than expecting one exact model response.
- **What ChatGPT did:** Added the live coaching endpoint, input validation, rate limiting, and prompt construction. Connected kilometer milestones in Android `RunViewModel` to the request and text-to-speech output. Added Android/backend tests and a command to preview 15 synthetic scenarios.
- **What I checked:** Nine targeted backend tests passed; Android unit tests and the debug APK build passed. Reviewed outputs for 15 scenarios. One request timed out during the initial run; the remaining run completed after the preview timeout was increased to 30 seconds.

#### Route minimum, regeneration, and graph-based reuse penalty (PR #100)

- **What I decided:** Reject distances below 0.5 km while accepting exactly 0.5 km. Let runners request another candidate set by varying waypoint angles. In the graph-based route algorithm, discourage reusing road segments and immediate reversals when an alternative route exists, while allowing a reversal if the graph has no alternative.
- **What ChatGPT did:** Added Android and backend distance validation; added the regeneration action, variation request value, loading/error feedback, route-segment reuse costs, and tests. Updated the route API documentation.
- **What I checked:** Android unit tests, debug APK build, and Gradle Sync passed. Thirty-five targeted backend tests passed.

#### OSM route geometry and waypoint connection

- **What I decided:** Preserve full OSM edge geometry, avoid immediately retracing a street at a waypoint when another connected path exists, and allow reversal when the street graph has no alternative.
- **What ChatGPT did:** Updated route serialization and local walking-graph construction to retain edge geometry, added compatibility handling for older geometry-free caches, and updated waypoint connection costs. Added tests for geometry and waypoint connection behavior.
- **What I checked:** Forty-seven backend tests passed.

#### TMAP pedestrian routing

- **What I decided:** Use TMAP's pedestrian routing API for route segments and retain the existing route generation flow and client response format.
- **What ChatGPT did:** Integrated TMAP pedestrian routing into backend route generation, handled provider responses/errors, and added tests for the integration and route flow.
- **What I checked:** Fifty-seven targeted backend tests passed. Generated a route manually in the Android emulator against the local backend.

#### Run voice guidance and route-input UX

- **What I decided:** Exclude vehicle-oriented `trunk` roads from the OSM walking graph, use a short sound effect instead of spoken “띵동,” and show the pace-section example only when the empty field is focused.
- **What ChatGPT did:** Updated the walking-graph filter and tests, replaced the spoken cue with a short Android tone, updated the pace-section placeholder behavior, and fixed a race in a route-generation test where a timed-out worker could affect a later mock call count.
- **What I checked:** Sixty-six targeted backend tests passed. Android unit tests and the debug APK build passed.

#### Telemetry health and live coaching events

- **What I decided:** Keep telemetry opt-in and exclude account, location, written-plan, and detailed error data. Add live-coaching use/latency and collect coarse anonymous crash and ANR events.
- **What ChatGPT did:** Added the missing dashboard template, telemetry event choices and migration, dashboard/API test coverage, Android live-coaching timing and app-session events, ANR detection from process-exit records, and updated consent descriptions.
- **What I checked:** Eight telemetry backend tests passed. Android unit tests and the debug APK build passed.

## 3. What AI did well

- Turned agreed feature behavior into Android and Django changes, with focused tests added alongside the implementation.
- Kept live coaching separate from GPS tracking and rule-based voice guidance so a slow or failed model request does not block ordinary run feedback.
- Helped validate both provider behavior and app behavior through test commands, synthetic coaching scenarios, and a manual emulator route-generation check.
- Helped document route API changes and telemetry fields as implementation changed.

## 4. What we had to check or correct

- **A later routing change removed an earlier algorithm behavior.** PR #100's graph-based implementation included a reuse penalty and tests for avoiding reused segments and immediate reversals. The later TMAP migration replaced the graph-based path-connection code. The current TMAP-based backend snapshot no longer contains that penalty or its tests, so the PR #100 behavior should not be described as present in the current route generator unless it is reimplemented around TMAP candidates.
- **LLM output and latency need separate checks.** Synthetic scenarios helped review coaching responses, but output quality is subjective and provider latency can vary. A timeout during the initial preview required a longer timeout for the remaining scenario run.
- **Automated tests do not replace device checks.** Route generation was manually checked in the emulator. Real GPS behavior, pedestrian route suitability, and spoken cue timing still require appropriate physical-device and outdoor testing.
- **Test results apply to the named snapshot and scope.** The passing targeted suites document those runs; they should not be combined into one overall pass count or treated as proof that later provider migrations preserve earlier behavior.

