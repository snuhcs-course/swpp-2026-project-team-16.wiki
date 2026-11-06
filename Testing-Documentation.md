# Testing Documentation

## Document Revision History

| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v0.1.0 | 2026-10-21 | Iteration 2: added test ownership and schedule, and the unit and integration testing plan with initial results | Yewon Lee |
| v0.1.1 | 2026-10-23 | Added results from `iteration-2-demo` after PRs #21–#24, ground-truth status, and scope notes for new files | Yewon Lee |
| v0.2.0 | 2026-11-06 | Iteration 3: updated the release overview with the live coverage report, AI-module validation notes, and acceptance testing findings for the deployed app | Anton |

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

## 4. Acceptance Testing (Starting in Iteration 3)


The app was successfully deployed and tested in the Iteration 3 release. Acceptance validation covered route generation, saved-route workflows, authentication, community exploration, group interactions, run tracking, and board features.

The overall result was successful: the product was deployed in working condition, and the main functions were demonstrated successfully. A small number of route-sharing issues were observed during acceptance testing, particularly during sharing the saved route. The deployment was still considered successful overall.

The current acceptance summary for Iteration 3 is therefore:

- Core route generation: successful
- Authentication and saved routes: successful
- Community and group flows: successful
- Route-sharing/review flow: mostly successful, with minor issues
- Deployment status: successfully deployed and tested overall



## 5. Alpha & Beta Testing (Iteration 5)

To be completed in Iteration 5.