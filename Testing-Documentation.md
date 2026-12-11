# Testing Documentation

## Document Revision History

| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v0.1.0 | 2026-10-21 | Iteration 2: added test ownership and schedule, and the unit and integration testing plan with initial results | Yewon Lee |
| v0.1.1 | 2026-10-23 | Added results from `iteration-2-demo` after PRs #21–#24, ground-truth status, and scope notes for new files | Yewon Lee |
| v0.2.0 | 2026-11-06 | Iteration 3: updated the release overview with the live coverage report, AI-module validation notes, and acceptance testing findings for the deployed app | Anton |
| v0.3.0 | 2026-11-20 | Iteration 4: added test owners for new features, results and coverage by layer from `iteration-4-demo` (`4ab8312`), the failing telemetry dashboard test, AI module tests for run coaching, and acceptance testing on emulators, the Render server, and physical-device runs | Yewon Lee |
| v0.4.0 | 2026-11-24 | Added the Iteration 5 alpha/beta testing plan and Live Kilometer Coaching testing  | SoonYoung Park |
| v0.4.1 | 2026-11-25 | Updated feedbacks on Alpha & Beta Testing  | SoonYoung Park |
| v0.4.2 | 2026-12-03 | Added Cycle 2 UAT results, acceptance-rate caveats, outdoor-test limitations, and the post-UAT fix/retest status | Soonyoung Park |
| v0.4.3 | 2026-12-03 | Added cross-feature AI validation methods and results for pace planning, briefing, and live coaching | Soonyoung Park |
| v0.4.4 | 2026-12-03 | Added Iteration 5 alpha results, limitations, and post-alpha fixes | Soonyoung Park |
| v0.5.1 | 2026-12-11 | Added post-tuning revalidation results for AI briefing and live coaching, including human/AI-judge agreement and remaining issues | Soonyoung Park |
| v0.5.2 | 2026-12-11 | Added beta tester survey results, recurring usability findings, and follow-up priorities | Soonyoung Park |


---

## 1. Test Responsibility & Schedule (Iteration 2)

### Who

The author of each feature is responsible for writing its tests in the same PR and keeping them up to date.

| Component (layer) | Files | Maintainer |
| :--- | :--- | :--- |
| Backend: route generation and street graph | `api/route_algorithm/algorithm.py`, `street_graph.py` | Yewon Lee |
| Backend: elevation, scoring, and LLM briefing | `api/route_algorithm/elevation.py`, `scoring.py`, `briefing.py`, `llm.py` | Yewon Lee |
| Backend: traffic signal counting | Signal-counting logic in `algorithm.py` | SoonYoung Park |
| Backend: accounts API | `api/views/auth.py` | Anton (log-in, Google sign-in, log-out); Yewon Lee (sign-up validation) |
| Backend: saved routes API | `api/views/routes.py`, `api/models.py` | Anton |
| Backend: place search | `api/services/tmap.py`, `place_translation.py`, `api/views/places.py` | Yewon Lee |
| Backend: ground-truth evaluation | `api/evaluation/ground_truth.py`, `ground_truth` command | Yewon Lee |
| Android Model (data layer) | `data/remote`, `data/repository`, `data/auth` | Yewon Lee; elevation in `RouteRepository`: SoonYoung Park |
| Android ViewModel | `AuthViewModel`, `MyPageViewModel`, route options in `RouteViewModel` | Yewon Lee |
| Android ViewModel (elevation) | Elevation and slope logic in `RouteViewModel` | SoonYoung Park |
| Android View (Compose UI) | `ui/**/*Screen.kt`, `RouteMap.kt` | Screen authors (manual testing) |

### When

- Before merging a PR, the author runs both test suites and confirms that all tests pass. If the PR changes shared code, the reviewer runs both suites as well.
  - Backend: `python manage.py test`
  - Android: `./gradlew :app:testDebugUnitTest`
- At the end of each iteration, we run all tests and generate both coverage reports from the latest `iteration-N-demo` commit. We then update the results below.
- CI is not set up yet. We plan to run the tests for every PR using GitHub Actions in Iteration 3.

### Iteration 4 Additions

| Component (layer) | Files | Maintainer |
| :--- | :--- | :--- |
| Backend: run coaching (style, plan, report, recommendation) | `api/services/run_coach.py`, `api/views/coach.py` | Yewon Lee; pace range and pace sections: SoonYoung Park |
| Backend: free runs, follow, invites, notifications, weather, challenges, recommendation | `api/views/*.py`, `api/services/notifications.py`, `weather.py`, `challenges.py`, `recommendation.py` | Yewon Lee |
| Backend: Google Places search and Render deployment | `api/services/google_places.py`, `render.yaml`, `build.sh` | Yewon Lee |
| Backend: telemetry | `api/views/telemetry.py`, `purge_telemetry_events` | SoonYoung Park |
| Android: run tracking logic | `RouteProgressMatcher`, `RunViewModel`, `RouteVoiceGuide` | Yewon Lee (off-route, leaving the run screen, voice cues in `RunViewModel`); SoonYoung Park (GPS accuracy, U-turns, voice guides) |
| Android: pace alerts and auto-pause | `PaceAlertController`, `RunAutoPauseController`, `RunSplitTracker` | SoonYoung Park |
| Android: ViewModels for new tabs | `CalendarViewModel`, `ChallengeViewModel`, `CommunityViewModel`, `GroupsViewModel`, `NotificationsViewModel`, `UserProfileViewModel` | Yewon Lee |
| Android: telemetry | `data/telemetry/Telemetry.kt` | SoonYoung Park |

---

## 2. Unit Testing & Integration Testing (Starting in Iteration 2)

### Plan

#### Frameworks

| Component | Test framework | Mocking / fakes | Coverage tool |
| :--- | :--- | :--- | :--- |
| Backend (Django) | Django test runner (`unittest`), DRF `APITestCase` | `unittest.mock`, fake street grid (`api/tests/fakes.py`), recorded TMAP responses (`api/tests/data`) | coverage.py 7.16.2 |
| Android | JUnit 4, kotlinx-coroutines-test | `FakeApiService`, fake elevation API, OkHttp MockWebServer, `MainDispatcherRule` | JaCoCo (Android Gradle plugin) |

#### Coverage Goals by Architecture (Line Coverage)

These targets were set before coverage was measured.

| Layer | Target | Why |
|---|:---:|---|
| Backend route algorithm (`api/route_algorithm`) | 85% | Contains the app’s main logic for route shape, elevation, scoring, and briefing. It is written in plain Python and can be tested independently. |
| Backend API and services (`api/views`, `api/services`, `api/models.py`) | 80% | Covers input validation and error responses. Some branches only run when an external service fails. |
| Android ViewModel | 60% | Covers screen state, including route options, saving, renaming, and deleting. These tests can run on the JVM using fakes. |
| Android Model (`data.*`) | 50% | Most of this layer is thin Retrofit or DataStore code. The main logic is in the interceptor and repositories. |
| Android View (Compose UI) | No target | Requires instrumented UI tests. For now, screens are checked manually on the emulator. |

#### Scope and Exclusions

- Backend coverage excludes `api/tests/*` and `api/migrations/*`, as specified in `backend/.coveragerc`.
- `api/management/commands/build_street_graph.py` is included in the coverage report but has no target. It downloads a 114 MB file, so it is run manually. The code it calls in `street_graph.py` is covered by unit tests.
- The Android Gradle plugin excludes generated code such as `R` and `BuildConfig`. Compose UI has no coverage target.
- Tests do not call external services. Overpass, Open-Meteo, Open-Elevation, Gemini, Google, and TMAP are mocked or faked. Backend tests use Django’s test database.
- `api/tests/test_route_flow.py` uses the real Seoul street graph. The tests in this file are skipped if `backend/data/street_graph/seoul_walk.pkl` is unavailable.
- **Added 2026-10-23:** `api/evaluation/ground_truth.py` (PR #22) and the `ground_truth` command are included in the coverage report but have no target. They are tools for checking data accuracy rather than app code. The command only prints results, and the logic in `ground_truth.py` is covered by tests.

#### Reproducible Commands

Backend (Python 3.14, run from `backend/`):

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
python manage.py migrate
python manage.py build_street_graph        # Needed for the 3 integration tests; otherwise, they are skipped
GOOGLE_CLIENT_ID=test coverage run manage.py test
coverage report                            # Use coverage html to generate an HTML report
```

`GOOGLE_CLIENT_ID` only needs to be set; any value works. Other API keys are not required because external calls are mocked.

Android (Gradle 9.5.0 wrapper, JDK 17 or later, run from `android_app/`):

```bash
./gradlew :app:testDebugUnitTest
./gradlew :app:createDebugUnitTestCoverageReport
# Report: app/build/reports/coverage/test/debug/index.html
```

### Results

#### Iteration 2: 2026-10-23, commit `4bf7655` (`iteration-2-demo`, after PRs #21–#24)

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|:---:|:---:|:---:|---|
| Backend route algorithm | Django test runner, mock, coverage.py | 85% | **88.0%** (574/652) ✅ | 10/23 | `coverage run manage.py test` |
| Backend API and services | Django test runner, mock, coverage.py | 80% | **95.5%** (379/397) ✅ | 10/23 | `coverage run manage.py test` |
| Android Model | JUnit, MockWebServer, JaCoCo | 50% | **69.5%** (191/275) ✅ | 10/23 | `./gradlew :app:createDebugUnitTestCoverageReport` |
| Android ViewModel | JUnit, coroutines-test, JaCoCo | 60% | **54.6%** (288/527) ❌ | 10/23 | `./gradlew :app:createDebugUnitTestCoverageReport` |
| Android View | — | — | 6.3% (82/1311) | 10/23 | Same |

**Overall coverage (current live backend report):** Backend 89% (2,396 statements; 2,142 covered; 254 missed); Android 26.5% (561/2,113 lines) as previously reported.

**Earlier run:** On 2026-10-21, commit `496a542` (PR #21 branch), backend route algorithm coverage was 88.0% and API and services coverage was 87.4%. Android coverage was unchanged. API and services coverage increased after Anton added authentication and saved-route tests in PRs #23 and #24: `views/routes.py` increased from 78% to 100%, and `views/auth.py` increased from 78% to 96%.

#### Iteration 3 live backend coverage: 2026-11-06

The backend total coverage is **89%**.

The report is based on the following totals:

- **Total statements:** 2,396
- **Statements covered:** 2,142
- **Statements missed:** 254
- **Overall backend coverage:** 89%

Notable module-level results from the same report include:

- `api/route_algorithm/algorithm.py`: **89%**
- `api/route_algorithm/briefing.py`: **80%**
- `api/route_algorithm/classes.py`: **72%**
- `api/models.py`: **95%**
- `api/views/auth.py`: **96%**
- `api/views/board.py`: **93%**
- `api/views/community.py`: **94%**
- `api/views/generate_route.py`: **94%**
- `api/views/groups.py`: **93%**
- `api/views/places.py`: **100%**
- `api/views/profile.py`: **100%**
- `api/views/routes.py`: **100%**

This matches the current Iteration 3 release status: the route-generation and social/community backend layers are all covered at a high level, and the remaining gaps are concentrated in more specialized route-generation utility code.

#### Test Counts

- **Backend:** 240 tests; 240 passed, 0 failed, and 0 skipped when the Seoul graph is built. Without the graph, the three tests in `test_route_flow.py` are skipped.
- **Android:** 34 tests; 34 passed, 0 failed, and 0 skipped.

| Area | Tests | What Is Checked |
|---|:---:|---|
| Backend `test_algorithm.py` | 11 | Loop and point-to-point routes, shortest-path fallback, three distinct options ranked by score, measured elevation gain and traffic signals in the briefing, routes without elevation data, and traffic signal counting |
| Backend `test_generate_route.py` | 15 | Route API validation, language handling, end point, options with their own temporary route IDs, and map server errors (503) |
| Backend `test_routes.py` | 17 | Saved route list, saving existing and temporary routes, duplicate saves, renaming, ownership, not-found responses, and deletion without removing the original route (PR #24) |
| Backend `test_auth.py` | 16 | Sign-up validation and duplicate emails, log-in, Google sign-in, log-out, and profile (PRs #15 and #23) |
| Backend `test_elevation.py` | 12 | 50 m sampling, total elevation gain, uphill sections, batching, lookup errors, and score formula |
| Backend `test_ground_truth.py` | 8 | Signal counting on a fixed route, pass/fail tolerance, pass rate and error, and route files (PR #22) |
| Backend `test_street_graph.py` | 7 | Walking filter, graph creation from an OSM file, traffic signals, area extraction, and Overpass fallback |
| Backend `test_route_flow.py` (integration) | 3 | Full flow on the real Seoul graph: start point → loop → elevation and signals → scoring → briefing → save → saved route list; also tests point-to-point routing and routes without elevation data |
| Backend places / translation / LLM / briefing / crossings / route names | 47 | `test_places` 11, `test_place_translation` 8, `test_llm` 7, `test_briefing` 10, `test_crossings` 6, `test_route_names` 5 |
| Android `RouteViewModelOptionsTest` | 10 | Input validation, route options, option switching, save state for each option, retry, and reset |
| Android `MyPageViewModelTest` | 7 | Renaming, swipe-to-delete, rollback after a failed deletion, and reset |
| Android `AuthInterceptorTest` | 6 | Token header and expired-session detection |
| Android `ServerMessageTest` | 4 | Mapping server errors to localized messages |
| Android `RouteRepositoryTest`, `RouteGeometryUtilsTest`, `ExampleUnitTest` | 7 | Slope calculation and route segmentation for slope colors |

#### Android ViewModel Coverage Below Target

Android ViewModel coverage is 54.6%, below the 60% target.

- `AuthViewModel` has 0% coverage. It creates its repository using the Android `Application` and DataStore, so it cannot be tested with a plain JVM test.
- The elevation summary text in `RouteViewModel` is not covered by tests yet.
- In Iteration 3, we will pass the repository into `AuthViewModel` or add Robolectric, then test sign-up validation and session handling. SoonYoung will add tests for the elevation summary.

#### Ground Truth (Data Accuracy, PR #22)

- Eight fixed routes in Seoul are stored in `backend/api/evaluation/ground_truth/`. Reviewers check the actual number of traffic signals using road-view imagery and compare elevation gain with another route service. They enter the results in `cases.json`. The command `python manage.py ground_truth evaluate` compares these values with the system’s measurements.
- The thresholds were set on 2026-10-21, before any ground-truth values were collected: traffic signal counts must be within ±2; elevation gain must be within 10 m or 30%; and at least 75% of cases must pass for each measure.
- **Status on 2026-10-23:** None of the eight cases has ground-truth values yet. The current system measurements already point to two issues to investigate: routes in central areas such as City Hall, Gangnam, and Hongdae return zero traffic signals, while flat routes in Yeouido and Banpo show 25–35 m of elevation gain.

#### Iteration 4: 2026-11-20, commit `4ab8312` (`iteration-4-demo`, after PRs #47–#74)

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|:---:|:---:|:---:|---|
| Backend route algorithm | Django test runner, mock, coverage.py | 85% | **90.4%** (887/981) ✅ | 11/20 | `coverage run manage.py test` |
| Backend API and services | Django test runner, mock, coverage.py | 80% | **93.0%** (2,797/3,008) ✅ | 11/20 | `coverage run manage.py test` |
| Android Model | JUnit, MockWebServer, JaCoCo | 50% | **51.7%** (833/1,611) ✅ | 11/20 | `./gradlew :app:createDebugUnitTestCoverageReport` |
| Android ViewModel | JUnit, coroutines-test, JaCoCo | 60% | **72.8%** (1,464/2,010) ✅ | 11/20 | Same |
| Android UI logic (non-Compose helpers in `ui/`) | JUnit, JaCoCo | — | 67.4% (390/579) | 11/20 | Same |
| Android View (Compose) | — | — | 0.9% (73/7,964) | 11/20 | Same |

**Overall:** Backend 90% (4,206 statements; 3,785 covered). Android 22.7% (2,760/12,164 lines). The Android total is low because Compose screens make up 65% of the lines and have no tests.

How the Android layers were counted: files in `data/` are the Model; files named `*ViewModel.kt` are the ViewModel; other files in `ui/` that contain no `@Composable` functions (for example `RouteProgressMatcher`, `RouteVoiceGuide`, `RunReport`, `CalendarModel`) are UI logic; files with `@Composable` functions and `MainActivity` are the View. In Iteration 2, UI logic was counted as part of the View.

**Changes since Iteration 2:**

- Android ViewModel coverage rose from 54.6% to 72.8% and now meets the target. Every ViewModel added in Iteration 4 has its own test class, and `RunViewModel` is at 92%.
- `AuthViewModel` is still at 0%. It still creates its repository from the Android `Application`, so it cannot run in a plain JVM test.
- Android Model coverage fell from 69.5% to 51.7%, close to the target. `RunTrackingService` (418 lines, 5%), `Push` (91 lines, 0%), and `Telemetry` (113 lines, 10%) need an Android `Context` and are not unit-tested. The pure logic they use (`RunFusion` 97%, `PaceAlertController` 95%, `RunSplitTracker` 100%, `RunAutoPauseController` 71%) is tested separately.
- Backend modules below 85%: `services/notifications.py` 58% (FCM sending in a background thread), `route_algorithm/classes.py` 70%, `route_algorithm/briefing.py` 81%, and `admin.py` 81%. The `build_street_graph`, `ground_truth`, and `purge_telemetry_events` commands are run by hand and have no tests.

#### Iteration 4 Test Counts

- **Backend:** 401 tests; 400 passed and **1 error**. The Seoul graph was built, so no tests were skipped.
- **Android:** 213 tests; 213 passed, 0 failed, and 0 skipped. PR #75 (not merged yet) adds 2 more tests, for 215.

**Failing test:** `test_telemetry.TelemetryDashboardTests.test_dashboard_shows_counts_and_uses_reported_result_denominator` fails with `TemplateDoesNotExist: api/telemetry_dashboard.html`. The template used by the staff dashboard (PR #74) is not in the repository, probably because the root `.gitignore` ignores `templates/`. The dashboard page will also fail on the deployed server until the template is committed. The other 6 telemetry tests pass.

New or extended test files in Iteration 4:

| Area | Tests | What Is Checked |
|---|:---:|---|
| Backend `test_run_coach.py` | 30 | Running style validation, plans from goal text, the selected distance overriding the LLM, pace range kept unchanged, pace sections (bounds, overlap, at most 12), LLM fallback, split statuses per section, coach comment and recommendation fallbacks, and report caching by language |
| Backend `test_places.py` | 33 | TMAP search for Korean, Google Places search and reverse lookup for English (en and ko results paired by place ID, nearest place within 100 m), and fallback to TMAP and Gemini |
| Backend `test_community.py` / `test_free_run.py` | 29 / 9 | Run recording with plans, splits, and off-route data; free-run paths (simplification and 200 m trimming); post-run ratings |
| Backend `test_groups.py` / `test_group_invites.py` | 25 / 7 | Private groups with passwords, invites limited to mutual followers, joining with an invite |
| Backend `test_social.py` / `test_nickname.py` / `test_profile.py` | 9 / 6 / 6 | Follow, following filters, public profiles, unique nicknames, account deletion |
| Backend `test_auth.py` | 21 | Adds sign-up through Google: an account for a new email, numbered usernames and nicknames when taken, invalid characters in usernames, and no account for an unverified email |
| Backend `test_notifications.py` | 11 | Notification types, no notification for your own actions, per-type settings, device tokens |
| Backend `test_weather.py` / `test_challenges.py` / `test_recommendation.py` | 10 / 10 / 8 | Fine-dust grades and running tips, streaks and personal bests by time zone, quests, recommendation score factors and reasons |
| Backend `test_telemetry.py` | 7 | Payload validation, unknown keys rejected, failure categories only on failures, no user linked, dashboard metrics (1 error, see above) |
| Android `RouteViewModelOptionsTest` / `RouteViewModelPlanTest` | 28 / 7 | Route mode with an optional destination, free runs, pace maker settings, editing pace sections |
| Android `RunViewModelTest` | 25 | Route progress and off-route counting without the run screen, keeping an active run, recording runs and free runs, reports, ratings, sharing, return routes |
| Android `RouteProgressMatcherTest` | 17 | Off-route entry after 4 s, rejoining anywhere, GPS accuracy margins, turn and U-turn detection |
| Android `PaceAlertControllerTest` / `RunAutoPauseControllerTest` / `RunSplitTrackerTest` | 5 / 3 / 2 | Slow and fast alerts once per section, 3 km/h minimum for slow alerts, pause and resume timing, kilometer milestones |
| Android `RunFusionTest` | 14 | GPS/IMU fusion, calibration, outlier rejection, and GPS-only fallback |
| Android ViewModels for new tabs | 10 + 4 + 13 + 14 + 4 + 5 | `CalendarViewModel`, `ChallengeViewModel`, `CommunityViewModel`, `GroupsViewModel`, `NotificationsViewModel`, `UserProfileViewModel` |
| Android `RunReportTest` / `CalendarModelTest` / `PreviewPathTest` / `RouteShareLinkTest` | 8 / 4 / 4 / 3 | Split durations and pace chart data, calendar shading levels, route previews, share links |

#### Coverage Reports

Backend (coverage.py):

<img width="868" height="1168" alt="image" src="https://github.com/user-attachments/assets/66935618-c1b4-4276-be28-f0506c5b34b3" />

Android (JaCoCo):

![Android coverage report](images/testing/iteration-2/android-coverage.png)

Android unit test results:

![Android unit test results](images/testing/iteration-2/android-tests.png)

---

## 3. AI Module Testing (Starting in Iteration 3)


The current Iteration 3 release includes AI-assisted route guidance and contextual metadata generation, with validation provided by the backend tests for `test_llm.py`, `test_briefing.py`, and `test_preferences.py`.

The AI layer is evaluated for Korean/English briefing generation, fallback behavior when the LLM service is unavailable, personalized route metadata, and route-scoring preference handling. The current release status confirms that AI outputs remain usable under degraded conditions and that the feature is treated as part of the app experience rather than a separate backend-only utility.

### Iteration 4: Run Coaching and Place Search

Iteration 4 uses Gemini for run plans, coach comments, and next-run recommendations (`test_run_coach.py`, 30 tests). The tests use a fake LLM and check:

- **Numbers come from code:** Pace bands, split statuses, and distances are computed in code. The tests check that the selected distance and pace range stay unchanged whatever the LLM returns.
- **Invalid LLM output:** Non-JSON replies, unknown run types, out-of-range distances, and overlapping or out-of-range pace sections all lead to the rule-based fallback plan.
- **LLM failure:** Timeouts and errors return the fallback plan, a template comment, and rule-based recommendations, so the report still works.
- **Prompt content:** The plan prompt includes the selected pace range and tells the LLM not to name a run type the runner did not use. This was added after physical-device runs showed labels such as "Easy Run" that the runner had not asked for.

English place search no longer uses Gemini in the request path. Google Places responses are mocked in `test_places.py`. The real API was checked by hand on 2026-11-18: 0.42–0.51 s for search and 0.27 s for the current-location lookup.


### Iteration 5: Live Kilometer Coaching (2026-11-24)

The app requests a short Gemini coaching cue after each completed kilometer. The request contains completed split paces, the pace plan, the next section's target pace, and nearby uphill information. It does not include GPS coordinates. The app speaks the existing rule-based kilometer summary immediately, then adds the AI response to the text-to-speech queue when it arrives. A failed AI request does not stop route guidance or the regular kilometer summary.

#### Automated Tests

- Backend: `python manage.py test api.tests.test_live_run_coach` — 9 tests passed.
- Android: `.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug --console=plain` — passed.
- Android tests cover sending the coaching context once at a kilometer milestone and skipping coaching after the run finishes.

#### Manual LLM Output Review

The management command `python manage.py preview_live_run_coaching --call` provides 15 synthetic scenarios and prints one real Gemini response for each. The scenarios cover steady pacing, sustained slower pacing, a fast start followed by a slowdown, pace changes, free runs without a plan, interval sections, and upcoming hills. The command does not create database records. Because it makes real API calls, it must be run explicitly with `--call`.

All 15 scenario outputs were reviewed manually. One request timed out with a 20-second timeout; after raising the test timeout to 30 seconds, the remaining scenarios returned outputs. The generated wording varied between calls, so the review checked whether the advice was relevant rather than matching exact expected text.

#### Findings

The model often used the recent pace trend and next target to suggest a controlled effort. Some responses were generic, and nearby uphill information was not mentioned consistently. These findings are recorded for future prompt review; the manual output review is not a deterministic quality test.

### Iteration 5: Cross-Feature AI Validation (2026-12-03)

We evaluated the three AI features with methods suited to their outputs. Pace plans were compared with expected answers. Briefing and coaching outputs were scored by two human reviewers and an LLM judge.

#### Method

All rubric ratings used a 1–5 scale. Reviewers also marked critical failures separately as yes/no.

- **Pace planning:** We ran 100 LLM cases across 20 scenario families, with five wording variations per family. A case passed only if the output had valid JSON, preserved the selected distance and pace range, used the expected number of segments, placed segment boundaries within 100 m of the expected boundaries, and kept each pace center within 15 seconds per km of the expected pace.
- **Briefing:** Two reviewers independently rated 40 synthetic route cases on:
  - **Factual grounding:** Route details match the supplied data; no unsupported or contradictory facts are added.
  - **Route coverage:** Relevant distance, elevation, crossings, and uphill information is included.
  - **Actionability:** The briefing gives useful preparation or running advice based on the route.
  - **Spoken clarity:** The wording is concise, natural, and easy to understand when heard aloud.
  - Reviewers separately flagged a critical failure for a material route-fact error.
- **Live coaching:** Two reviewers independently rated 40 synthetic run scenarios on:
  - **Pace-context fit:** Advice reflects recent splits, pace trends, and the current target.
  - **Priority alignment:** Advice respects the runner’s stated priority, such as finishing comfortably or following a pace goal.
  - **Actionability and safety:** Advice is practical, safe, and consistent with the run context.
  - **Spoken clarity:** The cue is concise and easy to follow while running.
  - Reviewers separately flagged a critical failure for a serious pace or context error, contradictory guidance, or unsafe advice.
- For briefing and coaching, an LLM judge scored the same outputs using the same criteria. We joined results by case ID and compared human-reviewer agreement, human and judge scores, and critical-failure flags.

#### Results

| Feature | Results |
|---|---|
| Pace planning | **100/100 cases passed** all automated checks. All five segment metrics were 100%; median latency was 3.36 s and p95 latency was 5.60 s. |
| Briefing | Human mean: **4.31/5**; LLM judge mean: **4.83/5**. Human scores were highest for factual grounding (4.81) and lower for actionability (3.94). Reviewers gave exactly the same score on 45% of rubric ratings and scores within one point on 89%. Both reviewers and the judge flagged BR-29 as a critical failure. |
| Live coaching | Human mean: **3.95/5**; LLM judge mean: **4.28/5**. Priority alignment scored 4.44, while pace-context fit scored 3.30. Reviewers gave exactly the same score on 30% of rubric ratings and scores within one point on 86%. Both reviewers flagged seven critical cases; one reviewer flagged two more. The judge identified only one of the nine cases flagged by at least one reviewer. |

#### Initial Findings and Tuning

The initial review found live-coaching pace-formatting errors and missed or incorrect uphill guidance. The live-coaching prompt and backend response checks were then changed to avoid speaking exact pace values, calculate the split-to-target difference before the LLM call, and add a deterministic cue for the nearest uphill when the model omits it. This was prompt and response-handling tuning; the Gemini model was not fine-tuned. The briefing feature was not changed as part of this tuning.

These controlled synthetic cases do not measure real-run satisfaction or replace alpha and beta testing.

### Iteration 5: Post-Tuning Revalidation (2026-12-11)

#### Method

- Re-evaluated the same 40 briefing cases and 40 live-coaching scenarios using the existing 1–5 rubric. Human A, Human B, and the AI judge each rated four dimensions per case; critical failures were recorded separately as yes/no.
- The coaching tuning changed the live-coaching prompt and backend safeguards. Briefing was re-run as a comparison, but was not tuned in this change.
- Human means below are the average of Human A and Human B across all 40 cases. Agreement is the number of matching A/B scores across 160 case-dimension pairs. AI-human correlation is Spearman's rho between the average human score and the AI-judge score for each dimension.

#### Results

| Feature | Human mean before → after | Change | AI-judge mean before → after | Human A/B exact agreement before → after | Human A/B within 1 point before → after |
|---|---:|---:|---:|---:|---:|
| Briefing | 4.31 → 4.58 / 5 | +0.27 | 4.83 → 4.86 / 5 | 45% → 61% (98/160) | 89% → 98% (157/160) |
| Live coaching | 3.95 → 4.27 / 5 | +0.32 | 4.28 → 4.66 / 5 | 30% → 54% (86/160) | 86% → 96% (154/160) |

| Feature and rubric dimension | Human mean before → after | Change | AI-judge mean after |
|---|---:|---:|---:|
| Briefing: factual grounding | 4.81 → 4.75 | -0.06 | 4.83 |
| Briefing: route coverage | 4.34 → 4.54 | +0.20 | 4.70 |
| Briefing: actionability | 3.94 → 4.45 | +0.51 | 4.93 |
| Briefing: spoken clarity | 4.15 → 4.60 | +0.45 | 4.98 |
| Live coaching: pace-context fit | 3.30 → 3.96 | +0.66 | 4.08 |
| Live coaching: priority alignment | 4.44 → 4.39 | -0.05 | 4.80 |
| Live coaching: actionability and safety | 3.84 → 4.04 | +0.20 | 4.75 |
| Live coaching: spoken clarity | 4.21 → 4.70 | +0.49 | 5.00 |

The live-coaching outputs contained no explicit `mm:ss` or `분·초` pace expressions in the 40 reviewed cases. All eight scenarios with an upcoming hill mentioned the hill and its distance. Human critical-failure flags fell from nine coaching cases in the first review to zero in this review. This is a positive result for the targeted issues, but it does not establish that the errors are eliminated beyond these 40 synthetic scenarios.

Briefing still had one critical factual issue: BR-26 had an unknown (`null`) signalized-crossing count, but the output stated there were no signalized crossings. Human B and the AI judge flagged it; Human A did not. The earlier critical case BR-29 was not flagged this time. The new result therefore shows a different, unresolved missing-data failure rather than a clean pass.

#### AI-Judge Agreement and Interpretation

| Dimension | Briefing AI-human rho before → after | Coaching AI-human rho before → after |
|---|---:|---:|
| Factual grounding / pace-context fit | 0.51 → 0.29 | 0.53 → 0.50 |
| Route coverage / priority alignment | 0.31 → 0.30 | 0.60 → 0.33 |
| Actionability / actionability and safety | 0.34 → 0.39 | 0.61 → 0.40 |
| Spoken clarity | -0.18 → 0.24 | 0.23 → Not calculable* |

*For post-tuning coaching, the AI judge assigned a score of 5 to spoken clarity in all 40 cases, so the correlation is undefined. AI-judge scores were higher than the human mean in both features. The judge is a comparison signal, not the quality ground truth; human scores and critical-failure review remain primary.

#### Conclusion and Follow-Up

- **Live coaching improved on the human ratings:** the overall mean rose by 0.32 points. Pace-context fit rose by 0.66 and spoken clarity by 0.49. No critical failure was flagged in the 40 scenarios. Pace-context fit remains just below the pre-set 4.0/5 target at 3.96, so coaching does not yet meet every dimension target.
- **Briefing's score rose, but this cannot be attributed to the coaching tuning:** briefing was not changed. Its actionability and clarity scores rose, but BR-26 still contains a critical unsupported claim when crossing data is unknown.
- **Human agreement improved in this rating round**, but agreement on critical flags still differed for BR-26. The AI judge's correlation with human scores did not improve consistently; spoken-clarity correlation for coaching could not be calculated because its scores were constant.
- Next, fix briefing behavior for unknown crossing counts, clarify the 3-versus-4 rubric anchors using examples, and re-run the affected briefing case. Keep the 40-case coaching set for a later regression check and include real-run feedback in beta.

The workbooks record case IDs and ratings but not the exact model identifiers or prompt commit for each run. Output stochasticity and model-version differences therefore cannot be separated from prompt effects. All scores are exploratory results from 40 synthetic cases per feature, not proof of real-world performance.

## 4. Acceptance Testing (Starting in Iteration 3)


The app was successfully deployed and tested in the Iteration 3 release. Acceptance validation covered route generation, saved-route workflows, authentication, community exploration, group interactions, run tracking, and board features.

The overall result was successful: the product was deployed in working condition, and the main functions were demonstrated successfully. A small number of route-sharing issues were observed during acceptance testing, particularly during sharing the saved route. The deployment was still considered successful overall.

The current acceptance summary for Iteration 3 is therefore:

- Core route generation: successful
- Authentication and saved routes: successful
- Community and group flows: successful
- Route-sharing/review flow: mostly successful, with minor issues
- Deployment status: successfully deployed and tested overall



### Iteration 4

In Iteration 4, we tested the app in three ways: on the emulator against the local server, on the emulator and real devices against the Render server, and by running routes on real devices.

| How | Problem found | Fix |
|---|---|---|
| Physical-device run | The planned distance followed the goal text ("last 1 km faster") instead of the selected distance. | Selected distance always wins (#63) |
| Physical-device run | Rejoining the route behind the last matched point kept the off-route warning on. | Whole-route search while off route (#63) |
| Physical-device run | Imprecise GPS fixes caused false off-route warnings. | Thresholds widen with GPS accuracy (#73) |
| Physical-device run | "Too slow" alerts played while waiting at crossings; labels like "Easy Run" appeared without being asked for. | 3 km/h minimum for slow alerts; run type labels removed (#73) |
| Emulator | The weather card did not appear until a fresh location arrived. | Show the cached briefing and use the last known location (#57) |
| Emulator against Render | "Continue with Google" could not create an account. | Google sign-in signs up new users (#66) |
| Emulator | The run notification opened a second copy of the app. | Notification reopens the existing instance (#68) |
| Emulator | English place autocomplete took 4–8 s. | Google Places for English (#69) |
| Emulator | "System default" was cut off in the theme and language buttons. | Full-width dropdowns (#71) |
| Code review | Route voice cues stopped after leaving the run screen. | Cues moved to `RunViewModel` (#75, open) |

Summary for Iteration 4:

- Run planning, pace maker, and run reports: successful after the fixes above; voice cues and pace alerts need more physical-device runs.
- Social, notifications, calendar, weather, and challenges: checked on the emulator when each PR was made; no problems remain open.
- Deployment on Render: successful; the app works on devices outside the local network.
- Telemetry: event upload passes its backend tests but has not been checked on the deployed server. The staff dashboard fails because its template is missing from the repository.

### Cycle 2 UAT Review (November 16-23, 2026)

#### Results

The UAT workbook contains 87 test steps on each of two participant sheets and one TA sheet. The two participant sheets recorded 66 Accepted, 2 Rejected, and 106 Not Tested results across 174 possible tester-step entries. The TA sheet has 87 Not Tested entries and no recorded outcomes; it is excluded from the participant acceptance rate.

- **Recorded acceptance rate:** 66 / (66 + 2) = **97.1%** among participant steps with an outcome.
- **Execution rate:** 68 / 174 = **39.1%** of the two participant sheets' planned entries received an outcome; 106 were Not Tested.
- **Comment-aware caveat:** Two entries marked Accepted have comments that conflict with the acceptance criteria: weekly/monthly goals appeared as text rather than rings, and a blocked group-deadline action showed no explanatory error. If these are counted as misses, the comment-aware rate is 64 / 68 = **94.1%**. The workbook statuses have not been silently changed.
- One participant entered 31 satisfaction ratings, averaging **4.74 / 5**.

#### Findings and Follow-up

The two explicit Rejected results were (1) a run that remained in the save-failed state after network service returned, and (2) a failure to create a route back to the start during a free run, with a server-connection message while the app was auto-paused. Comments also noted route generation taking about one minute, unclear placement of sign-up validation messages, the text-based goal display instead of progress rings, a missing explanation when a group action was blocked, and an offline network error being described as a server problem.

A participant also reported that after finishing a run as a guest, they could not continue with later checks. The related workbook row is a Not Tested case for the signed-out run report. Its expected behavior is that the chart and splits remain visible while account-only coaching/recommendations prompt the user to sign in. The note indicates a test-flow or authentication precondition issue; it does not establish that the expected signed-out behavior failed.

The team reports that the UAT follow-up fixes were merged. The signed-out run-report note appears to describe a test-flow or authentication precondition issue rather than a confirmed product defect. The submitted UAT workbook records the original observations and does not contain post-fix retest results, so regression verification should be tracked separately.

#### Limitations and Release Plan

Many run-tracking scenarios depend on live GPS, sustained movement, or enough distance to reach a route milestone. A short indoor session cannot validate GPS accuracy, background tracking, route rejoining, return-to-start guidance, or kilometer-based coaching. Outdoor testing also requires a safe route and more time; cold weather and the steep campus environment made full runs impractical for some testers. Not Tested is not a failure, but it also is not evidence that a feature works. Some non-running social and account scenarios were also left untested, so outdoor conditions do not explain every blank entry.

The team will run focused regression checks for all eight fixes and prioritize GPS-dependent flows in a safe, flatter outdoor location. OneStore submission was rejected and will be submitted for re-evaluation. If approval is unavailable for testing distribution, the team will share a versioned APK directly through a course-approved link or GitHub Release, with install steps and known limitations.

## 5. Alpha & Beta Testing

### Goals

Alpha testing on November 30 is a rehearsal for beta testing. In addition to checking whether first-time users can complete RunTime's main tasks, the team will verify that consent-based telemetry is recorded, uploaded, and visible in the staff dashboard. Alpha findings will be used to fix setup, usability, functional, and telemetry issues before beta begins.

Beta testing will check whether the app works for users on their own Android phones and networks. The team will combine aggregated telemetry with task observation and tester feedback to assess reliability, the usefulness of AI-assisted running features, and how RunTime compares with apps testers already use.

### Alpha Testing Plan

#### Participants and Setting

- **Date:** Monday, November 30, 2026, in-class.
- **Participants:** Students assigned to test RunTime through the in-class alpha testing process; approximately 3-4 testers are expected.
- **Setting:** Team memebers can help with installation or a blocker, but should not guide normal task completion.
- **App version:** The team will provide the APK built from the Iteration 5 candidate commit. The exact version and commit will be recorded before testing.

#### Tester Requirements

- An Android phone running Android 13 (API 33) or later. An Android phone that meets this requirement is sufficient; an iPhone is not supported.
- An internet connection is required for sign-in, place search, route generation, maps, and AI features.
- Testers must allow location access when prompted to try run tracking. They may also be prompted to allow notifications or physical activity access.
- A short outdoor walk or run in a safe public area is needed to check GPS tracking. Testers should not use a private home address as a start point.
- No sample files, photos, or model downloads are required.

#### Scenarios

| ID | Scenario and user goal | Preconditions and actions | Expected behavior and completion criteria | Estimated time |
|---|---|---|---|---:|
| S1 | **Create an account and enter the app.** The tester wants to access RunTime’s main features. | Install the APK, open the app, and sign up with an email address the tester can access. | The account is created, the tester can reach the main screen, and no unexplained connection error blocks the flow. | 3 min |
| S2 | **Find a place and generate a route.** The tester wants a route near a chosen starting point. | Search for a public place, select it as the start, choose a distance, and generate route options. An end point may be added if desired. | Place suggestions appear, route generation completes, and the tester can view the route options on the map. | 5 min |
| S3 | **Create and adjust a pace plan.** The tester wants the plan to reflect a distance and running goal they chose. | Set a total distance and pace range, enter a goal such as “run comfortably, then speed up for the last 1 km,” and generate the plan. Review and edit the structured pace sections. | The plan shows understandable pace targets by section. The selected total distance is retained, and the tester can edit the plan before continuing. | 5 min |
| S4 | **Track a short run.** The tester wants to follow a generated route and see live running information. | Start a route, grant location permission when prompted, and walk or run briefly in a safe outdoor area. Try the available pause and resume controls. | The app displays the tester’s location and updates run information such as distance and elapsed time. The tester can identify the route guidance and pause or resume the run. | 7 min |
| S5 | **Finish and review a run.** The tester wants to understand the result of the run. | Finish the short run and open its summary. Sign in if requested. | The app shows the run summary, including recorded statistics and available split or coaching information. The tester can tell whether the run was saved or what action is needed to save it. | 4 min |

**Total estimated execution time: 25-30 minutes.**

For each scenario, an observer records whether it was completed independently, completed with help, or not completed; time on task; visible errors; and points of confusion.

#### Alpha Telemetry Rehearsal

Telemetry is consent-based. At least one alpha tester should opt in so the team can perform an end-to-end telemetry check. A tester who does not opt in can still complete the scenarios and give feedback. The team must not pressure testers to enable sharing.

Telemetry payloads are limited to event name, outcome, duration, coarse failure category, and app version. They are not intended to include account identifiers, GPS or route coordinates, place names or search text, written plans, credentials, device IDs, or crash messages/stack traces. Events are queued on the device while offline and uploaded in batches. The backend stores accepted events in the telemetry event table; staff can inspect aggregate results at `/telemetry/dashboard/` using a Django account with `is_staff=True` (the app login alone does not grant dashboard access).

| Core story | Expected telemetry events | Measures available | Storage and alpha verification |
| --- | --- | --- | --- |
| S1 Account creation/sign-in | `authentication` | Outcome, duration, coarse failure category, app version | Backend telemetry event table and staff dashboard. After an opted-in test, confirm the event arrives and its outcome/version are visible. Do not enter credentials in telemetry. |
| S2 Place search and route generation | `place_search`, `route_generation` | Outcome, duration, coarse failure category, app version | Confirm a search event and route-generation event are uploaded and visible. Compare counts and outcomes with the observer’s scenario sheet. Search terms and location names must not appear in the event payload. |
| S3 Pace plan | `pace_plan` | Outcome, duration, coarse failure category, app version | Confirm a pace-plan event is visible after generation; compare outcome/duration to the observed attempt. The written goal and pace text must not appear in telemetry. |
| S4 Run tracking | `run_session` | Session outcome and duration, coarse failure category, app version | Confirm the run-session event is visible after finishing or leaving the session. GPS coordinates and route geometry must not be present. |
| S5 Run review | `run_report` | Outcome, duration, coarse failure category, app version | Confirm a report event is uploaded and visible after the summary is opened/generated. |
| Any scenario | `app_crash` when the app's uncaught-exception handler records one | Crash event count and app version; no crash text or stack trace | Confirm a deliberately induced crash is **not** required. If a crash occurs naturally, verify the aggregate event appears; do not create unsafe test conditions. |

**Alpha check procedure:**

1. Record the APK version/commit, and have one tester enable usage-stat sharing through the in-app consent flow.
2. Complete S1–S5. Note scenario start/end times and visible outcomes on the observer sheet.
3. Allow the app to upload queued events while online. Check the staff dashboard and backend records for the expected event types, outcomes, durations, failure categories (when applicable), and app version.
4. Compare event counts/outcomes with the observer sheet. Check that payloads do not contain prohibited personal or location data. Also verify that a tester who declines sharing can still use the app and submit feedback.
5. Record missing, duplicate, delayed, or incorrect events as telemetry bugs and resolve them before relying on beta metrics.

**Live-coaching telemetry:** a dedicated `live_coaching` event was added after the initial alpha plan. During beta, verify that consented coaching requests and outcomes appear in the telemetry dashboard; compare them with tester reports. Do not infer coaching-call counts or latency from `run_session` alone.

#### Alpha Feedback and Issue Handling

After the scenarios, testers complete a short form covering task completion, confusing steps, perceived usefulness, and errors. Use 1–5 ratings for ease of use and confidence in results, plus a free-text response about the most useful and least clear part.

Classify reports as:

- **Blocker:** A core task cannot be completed or the app cannot be used.
- **Major:** A core task needs a workaround or produces a misleading result.
- **Minor:** The task works, but the experience is confusing or inconvenient.
- **Cosmetic:** A visual or wording issue that does not prevent task completion.

Prioritize Blocker and Major issues before beta. Verify each fix against the reported steps and record the result in the issue tracker.

### Beta Testing Plan

#### Intended Testers, Recruitment, and Schedule

- **Period:** Monday, December 7 through Friday, December 11, 2026.
- **Target:** Five testers outside the development team who run at least once per week, ideally university students or working adults. Include a mix of current running-app users and runners who mainly track runs with a basic phone/watch app.
- **Recruitment status:** 4 beta survey responses were received. The total number recruited and any nonrespondents were not recorded.
- **Setting:** Testers use their own supported Android phones and networks without a team member guiding routine use.

#### Release and Device Requirements

- **OneStore:** The current submission was rejected; the team plans to request a review again. If approval is not available by alpha/beta distribution, provide a versioned APK directly through a GitHub Release or course-approved download link.
- APK release notes include version, commit SHA, install steps, and known limitations.
- **Supported device:** Android 13 (API 33) or later; one supported Android phone is sufficient. iOS is unsupported.
- Internet is required for account, maps, route, and AI functions. Location is required for run tracking.
- Use a safe public route; testers should not interact with the phone while running.

#### Beta Procedure and Data Collection

Each tester is asked to complete at least one route-and-run session during the week:

1. Sign up or log in.
2. Search a public starting place and generate a route.
3. Create or edit a pace plan.
4. Start a short run or walk and try location tracking and live coaching.
5. Finish the activity and review the run summary.
6. Submit the beta feedback form, including optional comparison with the running app they normally use.

The team will derive:

- Task completion rate and independent completion rate for route generation, pace planning, run tracking, and run review.
- Time on task and failure categories from consented aggregate telemetry, checked against tester reports.
- Whether generated routes and editable pace plans feel usable for a real run.
- Whether the AI briefing, pace plan, live coaching, and post-run feedback are relevant, understandable, and worth using.
- Perceived differences from the tester’s current running app, including what RunTime does better, worse, or uniquely.
- Satisfaction and confidence ratings, plus the most important requested improvement.

**Feedback questions:**

- “Was the generated route and pace plan practical for the run you wanted to do? What would you change?”
- “Compared with the running app you normally use (if any), what felt more useful or less useful in RunTime?”
- “Was the AI coaching relevant and easy to act on while running? Give one example or explain why not.”
- “How satisfied were you overall (1–5), and what is the one change that would most increase your likelihood of using RunTime again?”

#### Beta Success Measures

- At least 80% of testers complete route generation and run review without direct help.
- No unresolved Blocker issue remains at the end of beta.
- Every reported Blocker or Major issue has a recorded triage decision: verified fix, documented workaround, or reason for deferral.
- Review all tester feedback on route/pace-plan usefulness, AI coaching usefulness, satisfaction, and comparison with existing apps before the final release decision.
- Report telemetry only as an aggregate diagnostic; do not use a small sample to claim broad statistical significance.

Telemetry remains consent-based during beta. Testers can participate and submit feedback even if sharing is off. Use the same event-to-dashboard checks rehearsed during alpha. Do not collect exact home locations or other unnecessary personal information.

#### Server Operation and Failover

- **Owner:** Lee Yewon, who has access to the Render account.
- **Monitoring:** Configure an UptimeRobot health check and Render alerts before beta. Check service health at least once per day during December 7–11, and after a tester reports an outage.
- **Recovery:** First restart the affected service in Render. If restart does not restore service, redeploy/rollback to the most recent known-good commit. Verify sign-in, place search, and route-generation health before announcing recovery.
- **Database:** Create and verify a database backup before beta begins. Keep the backup and rollback commit details available to the service owner.
- **Tester notification:** Create a beta tester group chat/open chat before beta. Use it to announce an outage, workarounds, recovery, and any required APK update.

#### Beta Issue Handling

Review reports at least once per day during beta. Use the same Blocker/Major/Minor/Cosmetic levels as alpha. For reproducible issues, record device model, Android version, app version, steps, expected behavior, and observed behavior. Retest fixes on a supported device before marking them complete.

### Testing Results

#### Alpha Results

- **Date and setting:** November 30, 2026; in-class alpha test.
- **App version and commit:** Iteration 5 APK; the tested commit SHA was not recorded.
- **Number of testers:** 3. All completed the setup. Two reported a strong match with the intended user profile; one reported a partial match.
- **Scenario completion:** All 15 scenario attempts were marked complete. Fourteen were completed without help; one S2 attempt was completed with difficulty.
- **Usability:** Mean SUS score was 82.5/100 (n=3). Treat this as descriptive feedback from a small sample.
- **AI feedback:** Pace-plan and briefing feedback was generally positive. Live coaching was confirmed by only one tester; the other two did not test or hear it. Feedback on the post-run report was limited because some testers did not complete an actual run.
- **Issues found:** Testers reported missing feedback for distances below 0.5 km, routes with repeated roads and unwanted U-turns, difficulty regenerating an unsatisfactory route, route cards covering the map, and limited visibility of run history or reports.
- **Testing limitations:** The in-class test did not establish outdoor GPS tracking, live coaching, or report quality based on a real run. The tester sheet also does not record a telemetry dashboard verification, so telemetry rehearsal status remains unconfirmed.
- **Summary:** The worksheet indicates that the main flows were understandable, but route quality and real-run behavior need further validation. The results are formative and should not be treated as evidence of broad user satisfaction or outdoor reliability.

#### Post-Alpha Changes

The team reports that the following changes were implemented and merged after alpha:

- Added a 0.5 km minimum-distance check in the app and rejection of requests below 500 m in the backend.
- Reduced route retracing by penalizing reuse of road segments from earlier route sections. Previously used roads may still be used when alternatives are unavailable.
- Added a “Regenerate route” action that requests new candidates using varied waypoint angles and shows progress while generating.
- Updated the route and map UI following feedback about map coverage and the black area below the map.
- Changed route and community sharing from text sharing to link sharing.
- Added community search and refresh controls.
- Made additional UI updates to the run-history experience.

These changes address reported usability and route-generation issues. Their effectiveness should be checked in a follow-up test, especially with outdoor GPS runs and route regeneration across varied starting locations.

#### Beta Results

- **Survey respondents:** 4. All reported running 1–2 times per week. One normally used Nike Run Club; three did not regularly use a running app.
- **Activities reported:** 4/4 generated a route and viewed an AI briefing; 1/4 made a pace plan; 3/4 checked navigation during an outdoor run; 2/4 tried live AI coaching; 2/4 reviewed a run record and AI report. One respondent used app features without running.
- **Ratings:** Overall satisfaction averaged **4.00/5** (n=4); likelihood to use RunTime again averaged **3.25/5** (n=4). AI briefing helpfulness averaged **3.25/5** (n=4). AI-coaching audio length/timing averaged **4.00/5** (n=4), though only two respondents reported trying AI coaching during a run.
- **Positive feedback:** Start-to-destination routes were more satisfying than return-to-start loops. Testers liked kilometer pace updates and comparisons with the preceding pace. The AI report’s next-run suggestions were described as motivating and useful.
- **Main issues:** Loop routes often included U-turns, repeated or visually indistinguishable segments, and unexpected detours; park-only requests were not reliably followed. Hill preferences sometimes led to stairs. Some turn cues were wrong or impossible to follow, and testers wanted clearer turnarounds, landmarks, and map zoom/location controls. The briefing was sometimes perceived as reading route statistics without adding context. Coaching was not memorable for some testers and was reportedly missed when pace increased. Some testers also found the route setup and controls difficult to understand on first use.
- **Follow-up priorities:** Improve loop-route adherence, reduce and visually distinguish repeated segments, and make route direction/turnarounds clearer. Recheck turn-by-turn cue direction, pause-state visibility, and map zoom behavior on physical devices. Make briefings more useful while grounding every claim in route data, and verify that coaching responds to both faster and slower pace changes. Add concise first-use guidance for route and pace controls.
- **Evidence limits:** These are self-reported results from four respondents, not a representative sample. The feedback form does not establish independent task-completion rates or task times. Two respondents tested live coaching and two reviewed run reports, so those feature ratings are based on limited exposure.
- **Release decision:** The survey identifies follow-up usability and route-guidance work. A release decision should also use the separate beta issue log, regression results, and telemetry dashboard review.
