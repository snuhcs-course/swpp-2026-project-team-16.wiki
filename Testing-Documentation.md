# Testing Documentation

## Document Revision History

| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v0.1.0 | 2026-10-21 | Iteration 2: added test ownership and schedule, and the unit and integration testing plan with initial results | Yewon Lee |
| v0.1.1 | 2026-10-23 | Added results from `iteration-2-demo` after PRs #21–#24, ground-truth status, and scope notes for new files | Yewon Lee |
| v0.2.0 | 2026-11-06 | Iteration 3: updated the release overview with the live coverage report, AI-module validation notes, and acceptance testing findings for the deployed app | Anton |
| v0.3.0 | 2026-11-20 | Iteration 4: added test owners for new features, results and coverage by layer from `iteration-4-demo` (`4ab8312`), the failing telemetry dashboard test, AI module tests for run coaching, and acceptance testing on emulators, the Render server, and physical-device runs | Yewon Lee |
| v0.4.0 | 2026-11-24 | Added the Iteration 5 alpha/beta testing plan and Live Kilometer Coaching testing  | SoonYoung Park |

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

## 5. Alpha & Beta Testing

### Goals

Alpha testing will check whether first-time users can complete the main RunTime tasks with the help provided in the app. We will use the results to find confusing screens, setup problems, and functional bugs before beta testing.

Beta testing will check whether the app works for users outside the development team in their usual environments. We will collect task completion, usability feedback, and bug reports, then prioritize and verify fixes before the iteration ends.

### Alpha Testing Plan

#### Participants and Setting

- **Date:** Monday, November 30, 2026, in-class.
- **Participants:** Students assigned to test RunTime through the in-class alpha testing process. We expect approximately 3-4 testers.
- **Setting:** Testers will use the app during the scheduled class session. Our team members will be available for setup issues but will avoid guiding testers through the tasks unless they are blocked.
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

For each scenario, the observer will record whether it was completed without help, completed with help, or not completed. They will also record the time taken, points of confusion, visible errors, and any steps where the tester hesitated.

#### Alpha Feedback and Issue Handling

Testers will be asked to complete a short feedback form after the scenarios. It will ask about task completion, confusing steps, perceived usefulness, and any errors. A 1–5 rating may be used for ease of use and confidence in the result.

The team will record bugs in the project issue tracker and classify them as follows:

- **Blocker:** A core task cannot be completed, or the app cannot be used.
- **Major:** A core task works only with a workaround or gives a misleading result.
- **Minor:** A task can be completed, but the experience is confusing or inconvenient.
- **Cosmetic:** A visual or text issue that does not prevent task completion.

The team will prioritize Blocker and Major issues before beta testing. Fixes will be verified against the reported steps and recorded in the issue tracker.

### Beta Testing Plan

#### Participants, Schedule, and Release

- **Period:** Monday, December 7 through Friday, December 11, 2026.
- **Participants:** Target five beta testers who are not members of the RunTime development team.
- **Setting:** Testers will install and use the app on their own Android phones and networks, without a team member guiding them through normal tasks.
- **Distribution:** By OneStore Download (If the registration went wrong, our team will provide a versioned APK built from the Iteration 5 beta commit through a GitHub Release or the course-approved download link. The release notes will include the version, commit SHA, installation steps, and known limitations.)
- **Supported devices:** Android 13 (API 33) or later. iOS is not supported.
- **Network and permissions:** Internet access is required. Location access is required for run tracking; other permissions should be granted only when the app requests them for a feature the tester chooses to try.
- **Safety:** Testers should use a safe public route and should not interact with the phone while running.

#### Beta Tasks

Testers will be asked to use the app for at least one complete route-and-run session during the testing period:

1. Sign up or log in.
2. Search for a public starting place and generate a route.
3. Try the pace plan, including editing the suggested plan if desired.
4. Start a short run or walk and check location tracking and live run information.
5. Finish the activity and review the summary.

Testers may also use other app features and report anything that seems broken or unclear. They are not required to run a particular distance or share a route from a private location.

#### Feedback and Success Measures

Testers will submit feedback through the team’s beta feedback form or issue tracker. The form will ask for:

- Which tasks they completed and which they could not complete.
- Any errors, unexpected behavior, or confusing instructions.
- Whether route generation, pace planning, run tracking, and the run summary worked as expected.
- The device model and Android version, if reporting a technical issue.
- Optional ease-of-use and usefulness ratings.

The team will use the following targets to assess the beta:

- At least 80% of testers complete the core route-generation and run-review tasks without direct help.
- No unresolved Blocker issue remains at the end of beta testing.
- Every reported Blocker or Major issue has a recorded triage decision, such as a verified fix, a documented workaround, or a decision to defer it with a reason.
- Feedback about pace-plan clarity and run tracking is reviewed before the final release decision.

Telemetry is a key measurement method for beta testing. RunTime includes telemetry for important app flows, and the team will use aggregated events alongside tester feedback to evaluate task completion and reliability. Testers will be asked to review the in-app usage-stat sharing setting. Events are sent only when a tester has enabled sharing; testers who leave it disabled can still participate, and their feedback will be collected through the form. Before beta testing, the team will verify that events reach the deployed backend and that the staff dashboard displays them correctly. Telemetry will not include exact home locations or other unnecessary personal information.

#### Beta Issue Handling

The team will review new reports at least once per day during the beta period. Reports will be classified using the same Blocker, Major, Minor, and Cosmetic levels as alpha testing. For reproducible bugs, the team will record the device, Android version, app version, steps to reproduce, expected behavior, and observed behavior. Fixes will be retested on a suitable device before being marked complete.

### Testing Results

#### Alpha Results

- **Date and setting:** 
- **App version and commit:** 
- **Number of testers:** 
- **Scenario completion:** 
- **Issues found:** 
- **Summary:** 

#### Beta Results

- **Testing period:** 
- **App version and commit:** 
- **Number of testers:** 
- **Scenario completion:** 
- **Issues found and fixes:** 
- **Feedback summary:** 
- **Release decision:** 