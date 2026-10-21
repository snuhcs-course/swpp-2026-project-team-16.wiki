# Testing Documentation

## Document Revision History
| Version | Date | Key Changes | Author |
| :--- | :--- | :--- | :--- |
| v0.1.0 | 2026-10-21 | Iteration 2: Test Responsibility & Schedule, Unit & Integration Testing (plan and first results) | Yewon Lee |

---

## 1. Test Responsibility & Schedule (Iteration 2)

### Who
The author of a feature writes its tests and submits them in the same PR. Each component has a maintainer who keeps its tests passing and up to date.

| Component (layer) | Files | Maintainer |
| :--- | :--- | :--- |
| Backend: route generation & street graph | `api/route_algorithm/algorithm.py`, `street_graph.py` | Yewon Lee |
| Backend: elevation, scoring, LLM briefing | `api/route_algorithm/elevation.py`, `scoring.py`, `briefing.py`, `llm.py` | Yewon Lee |
| Backend: traffic signal counting | signal counting in `algorithm.py` | SoonYoung Park |
| Backend: accounts API | `api/views/auth.py` | Anton (log-in, Google, log-out), Yewon Lee (sign-up validation) |
| Backend: saved routes API | `api/views/routes.py`, `api/models.py` | Anton |
| Backend: place search | `api/services/tmap.py`, `place_translation.py`, `api/views/places.py` | Yewon Lee |
| Android Model (data layer) | `data/remote`, `data/repository`, `data/auth` | Yewon Lee; elevation in `RouteRepository`: SoonYoung Park |
| Android ViewModel | `AuthViewModel`, `MyPageViewModel`, route options in `RouteViewModel` | Yewon Lee |
| Android ViewModel (elevation) | elevation and slope parts of `RouteViewModel` | SoonYoung Park |
| Android View (Compose UI) | `ui/**/*Screen.kt`, `RouteMap.kt` | Screen authors (manual testing) |

### When
- **Before a PR is merged:** the author runs both suites below, and all tests must pass. The reviewer re-runs them for PRs that change shared code.
  - Backend: `python manage.py test`
  - Android: `./gradlew :app:testDebugUnitTest`
- **End of each iteration:** the full suites and both coverage reports are run on the latest `iteration-N-demo` commit, and the Results section below is updated.
- **CI:** not set up yet. Running the suites on every PR with GitHub Actions is planned for Iteration 3.

---

## 2. Unit Testing & Integration Testing (starting from Iteration 2)

### Plan

#### Frameworks
| Component | Test framework | Mocking / fakes | Coverage tool |
| :--- | :--- | :--- | :--- |
| Backend (Django) | Django test runner (`unittest`), DRF `APITestCase` | `unittest.mock`, fake street grid (`api/tests/fakes.py`), recorded TMAP responses (`api/tests/data`) | coverage.py 7.16.2 |
| Android | JUnit 4, kotlinx-coroutines-test | `FakeApiService`, fake elevation API, OkHttp MockWebServer, `MainDispatcherRule` | JaCoCo (Android Gradle plugin) |

#### Coverage goals by architecture (line coverage)
Targets were set before the first measurement.

| Layer | Target | Why |
| :--- | :---: | :--- |
| Backend route algorithm (`api/route_algorithm`) | 85% | Core business logic (route geometry, elevation, scoring, briefing); pure Python and easy to isolate. |
| Backend API & services (`api/views`, `api/services`, `api/models.py`) | 80% | Request validation and error responses; some branches depend on external services. |
| Android ViewModel | 60% | UI state logic (options, save state, rename, delete); testable on the JVM with fakes. |
| Android Model (`data.*`) | 50% | Mostly thin Retrofit / DataStore wrappers; the interceptor and repositories carry the logic. |
| Android View (Compose UI) | no target | Composables need instrumented UI tests; checked manually on the emulator for now. |

#### Scope & exclusions
- Excluded from backend coverage: `api/tests/*`, `api/migrations/*` (`backend/.coveragerc`).
- `api/management/commands/build_street_graph.py` is counted but has no target: it downloads a 114MB extract and is checked manually; the graph-building logic it calls (`street_graph.py`) is unit-tested.
- Android: generated code (`R`, `BuildConfig`) is excluded by the Android Gradle plugin; Compose UI has no target (see above).
- External dependencies are never called in tests: Overpass, Open-Meteo, Open-Elevation, Gemini, Google, and TMAP are mocked or replaced with fakes; the backend uses Django's test database.
- Integration test `api/tests/test_route_flow.py` uses the real local Seoul street graph and is skipped when `backend/data/street_graph/seoul_walk.pkl` does not exist.

#### Reproducible commands
Backend (Python 3.14, from `backend/`):
```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
python manage.py migrate
python manage.py build_street_graph        # needed for the 3 integration tests; otherwise they are skipped
GOOGLE_CLIENT_ID=test coverage run manage.py test
coverage report                            # coverage html for an HTML report
```
`GOOGLE_CLIENT_ID` only has to be set (any value); no other API keys are needed because all external calls are mocked.

Android (Gradle 9.5.0 wrapper, JDK 17+, from `android_app/`):
```bash
./gradlew :app:testDebugUnitTest
./gradlew :app:createDebugUnitTestCoverageReport
# report: app/build/reports/coverage/test/debug/index.html
```

### Results

#### Iteration 2: 2026-10-21, commit `496a542` (branch `iteration-2/test/app-unit-tests`, PR #21)

| Component | Frameworks | Target | Actual | Date | Command / Report |
| :--- | :--- | :---: | :---: | :---: | :--- |
| Backend route algorithm | Django test runner, mock, coverage.py | 85% | **88.0%** (574/652) ✅ | 10/21 | `coverage run manage.py test` |
| Backend API & services | Django test runner, mock, coverage.py | 80% | **87.4%** (347/397) ✅ | 10/21 | `coverage run manage.py test` |
| Android Model | JUnit, MockWebServer, JaCoCo | 50% | **69.5%** (191/275) ✅ | 10/21 | `./gradlew :app:createDebugUnitTestCoverageReport` |
| Android ViewModel | JUnit, coroutines-test, JaCoCo | 60% | **54.6%** (288/527) ❌ | 10/21 | `./gradlew :app:createDebugUnitTestCoverageReport` |
| Android View | — | — | 6.3% (82/1311) | 10/21 | same |

Totals: backend 85% (925/1094 statements), Android 26.5% (561/2113 lines).

**Test counts**
- Backend: 103 tests, 103 passed, 0 failed, 0 skipped (with the local street graph built; without it, the 3 tests in `test_route_flow.py` are skipped).
- Android: 34 tests, 34 passed, 0 failed, 0 skipped.

| Area | Tests | What is checked |
| :--- | :---: | :--- |
| Backend `test_algorithm.py` | 11 | Loop / point-to-point / shortest-path fallback, 3 distinct options ranked by score, measured climb and signals in the briefing, routes without elevation, traffic signal counting |
| Backend `test_generate_route.py` | 15 | Route API validation, languages, end point, options with their own temporary route IDs, map server errors (503) |
| Backend `test_elevation.py` | 12 | 50m sampling, total climb, uphill sections, batching, lookup errors, score formula |
| Backend `test_street_graph.py` | 7 | Walking filter, building from an OSM file, traffic signals, cutting out an area, Overpass fallback |
| Backend `test_route_flow.py` (integration) | 3 | Start point → loop → elevation / signals → scoring → briefing → save → saved list on the real Seoul graph; point-to-point; no elevation |
| Backend auth / routes / places / LLM / briefing / crossings | 55 | `test_auth` 8, `test_route_names` 5, `test_places` 11, `test_place_translation` 8, `test_llm` 7, `test_briefing` 10, `test_crossings` 6 |
| Android `RouteViewModelOptionsTest` | 10 | Input validation, options, switching, save state per option, retry, reset |
| Android `MyPageViewModelTest` | 7 | Rename, swipe-to-delete with rollback on failure, reset |
| Android `AuthInterceptorTest` | 6 | Token header, expired-session detection |
| Android `ServerMessageTest` | 4 | Server error → localized message mapping |
| Android `RouteRepositoryTest`, `RouteGeometryUtilsTest`, `ExampleUnitTest` | 7 | Slope calculation and route splitting for slope colors |

**Below target: Android ViewModel (54.6% vs 60%)**
- `AuthViewModel` is at 0%: it builds its repository from the Android `Application` and DataStore, so it cannot run in a plain JVM test.
- The elevation summary text in `RouteViewModel` is not covered yet.
- Action for Iteration 3: pass the repository into `AuthViewModel` (or add Robolectric) and test sign-up validation and session handling; add tests for the elevation summary (SoonYoung Park).

**Coverage reports**

Backend (coverage.py):

![Backend coverage report](images/testing/iteration-2/backend-coverage.png)

Android (JaCoCo):

![Android coverage report](images/testing/iteration-2/android-coverage.png)

Android unit test results:

![Android unit test results](images/testing/iteration-2/android-tests.png)

---

## 3. AI Module Testing (starting from Iteration 3)
To be completed in Iteration 3.

## 4. Acceptance Testing (starting from Iteration 3)
To be completed in Iteration 3 (plan) and Iteration 4 (results).

## 5. Alpha & Beta Testing (Iteration 5)
To be completed in Iteration 5.
