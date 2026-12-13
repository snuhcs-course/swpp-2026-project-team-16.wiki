# RunTime Release Readiness Report

**Team:** 16 (Yewon Lee, Soonyoung Park)  
**Final commit SHA:** [`ee70976affb30e42d5fbdc6ead1bc1af418574f1`](https://github.com/snuhcs-course/swpp-2026-project-team-16/commit/ee70976affb30e42d5fbdc6ead1bc1af418574f1)  
**Decision: Conditional Go for controlled, invitation-only distribution; No-Go for public release**

## 1. Executive summary and release decision

RunTime completed Iteration 5 UAT, an in-class alpha with three testers, post-tuning AI revalidation, and an external beta survey with four respondents.

Testing identified loop-route quality issues, unreliable turn cues and limited map control, one critical factual error in AI briefing (BR-26), live-coaching pace-context fit below its 4.0/5 target (3.96/5), recurring live-coaching server failures during the beta period (5 of 11 requests since 5 Dec), and route-generation success below its 90% target (75.4% overall; 86.8% when invalid-input rejections are excluded).

The evaluated Iteration 5 beta APK was built from commit [`ee70976affb30e42d5fbdc6ead1bc1af418574f1`](https://github.com/snuhcs-course/swpp-2026-project-team-16/commit/ee70976affb30e42d5fbdc6ead1bc1af418574f1), and its Android Build workflow succeeded. The APK was distributed to invited testers through https://github.com/snuhcs-course/swpp-2026-project-team-16/actions/runs/47629357034 because the OneStore submission was rejected.

**Decision: Conditional Go for limited, invitation-only distribution; No-Go for public release** until the route, navigation, and AI quality priorities identified during testing have been addressed and verified.

## 2. Evaluation scope and evidence

| Evidence | Observed result | Scope and limitation |
|---|---|---|
| Cycle 2 UAT | 66 accepted, 2 rejected, 106 not tested across 174 participant-step entries; 97.1% acceptance among attempted entries; 94.1% when two contradictory “Accepted” comments are treated as rejected; satisfaction 4.74/5 | Two participant sheets; only 39.1% of possible entries were attempted. Outdoor GPS scenarios were difficult to run in class. |
| Alpha, 30 Nov 2026 | 3 testers; 15/15 scenario attempts complete; 14 without help; SUS 82.5/100 | Limited evidence for real outdoor GPS, live coaching, and real-run reports. (Tested commit SHA: `21115e0b9a24b3f4c2dd7cc64d972171567678e6`) |
| AI validation, 11 Dec 2026 | 100 pace cases; 40 briefing cases; 40 coaching scenarios; two human reviewers and an LLM judge for briefing/coaching | Synthetic, controlled cases. (Tested commit SHA: `ee70976affb30e42d5fbdc6ead1bc1af418574f1`) |
| Beta survey, 7–11 Dec 2026 | 4 responses; overall satisfaction 4.00/5; reuse intention 3.25/5 | Self-reported convenience sample; no task-time or independent-completion records. Only 2/4 tried live coaching and 2/4 reviewed a run report. |
| Operational telemetry, as of 12 Dec 2026 | 47 opted-in sessions, 413 events, 0 reported crashes, 0.0% ANR proxy | Aggregate since 12 Sep, not separable to beta participants. A 7-day window (since 5 Dec) is reported only for live coaching. |
| Automated tests and coverage | 670+ backend and 400+ Android tests; backend overall coverage 85%; route algorithm 89.0%; backend API/services 84.5%; Android ViewModel 83.1%; Android data models 56.8% | Backend and Android automated test suites; Iteration 5 coverage results |

## 3. Quantitative telemetry analysis

The beta plan defines success rate as `succeeded / (succeeded + failed)`, and response time as the mean recorded duration. These dashboard figures are aggregate operational telemetry, not beta-only results. The sample is small and opt-in; use counts are operations, not unique users.

| Feature | Uses | Observed success | Beta-plan target | Mean response | Target | Assessment |
|---|---:|---:|---|---:|---:|---|
| Route generation | 61 | 75.4% | ≥90% | 10.4 s | ≤30 s | Below success target. Of 15 failures, 8 were invalid-input rejections, 4 were network failures, and 3 were server failures. Valid-input success was 86.8% (46/53), also below target. |
| Place search | 47 | 100% | ≥85% | 0.54 s | ≤3 s | Meets both targets in the aggregate sample. |
| Pace planning | 3 | 100% | ≥90% | 6.8 s | ≤10 s | Meets targets, but only three operations were recorded. |
| Run report | 16 | 100% | ≥85% | 8.0 s | ≤10 s | Meets targets in the aggregate sample. |
| Live coaching | 17 | 64.7% | No success-rate threshold; latency ≤10 s | 6.0 s | ≤10 s | Mean latency meets target; success is weak. All 6 failures were server errors, and 5 of them occurred after the 5 Dec coaching update (6 of 11 requests succeeded since 5 Dec). |
| Authentication | 32 | 53.1% | ≤5 s average | 0.48 s | ≤5 s | All 15 failures were classified as input errors (rejected credentials or invalid input), not server errors. Telemetry does not record the specific cause of each rejection. |
| Run sessions | 22 | 20 completed | No numeric target | — | — | Completion ratio 90.9%; events cannot be linked to beta survey respondents. |

Zero crashes and a 0.0% ANR proxy are recorded against the beta plan’s `<1%` goal. Telemetry is opt-in and aggregated across the reporting period, so the results cannot be attributed to individual beta participants. The ANR rate is a delayed, consent-limited proxy based on app-process records and session starts.

## 4. AI quality and user value

### Controlled validation against the pre-set criteria

| Feature | Pre-set criterion | Result | Readiness interpretation |
|---|---|---|---|
| Pace planning | Preserve distance and pace range; segment-count pass ≥85%; boundaries within 100 m ≥85%; segment pace within ±15 s/km ≥90%; each intent ≥80% | 100/100 cases passed every automated check. Median latency 3.36 s; p95 5.60 s. | Meets the defined synthetic-case criteria. |
| AI briefing | Human mean ≥4.0/5 on each of factual grounding, route coverage, actionability, and spoken clarity; zero critical failures | Human overall mean 4.58/5; dimension means 4.75, 4.54, 4.45, and 4.60. One critical failure in 40 cases: BR-26 claimed no signalized crossings although the input count was unknown. | Dimension means meet target; zero-critical-failure criterion does not. Unknown route data needs explicit handling. |
| Live coaching | Human mean ≥4.0/5 on pace-context fit, priority alignment, actionability/safety, and spoken clarity; zero critical failures | Human overall mean 4.27/5; dimension means 3.96, 4.39, 4.04, and 4.70. Zero critical failures in 40 scenarios. No explicit pace-format errors; hill cues appeared in all 8 uphill cases. | Zero critical failures in this sample, but pace-context fit is 0.04 below target. Synthetic results do not establish outdoor reliability. |

After coaching prompt and response-handling changes, its human mean rose from 3.95 to 4.27/5, and pace-context fit rose from 3.30 to 3.96/5. The briefing mean rose from 4.31 to 4.58/5. The AI judge scored above the human mean for both features (briefing 4.86; coaching 4.66). Its rank correlation with human scores varied by rubric, and it could not be calculated for coaching spoken clarity because it assigned 5/5 to every case. Human review remains necessary.

### Beta user feedback

Four respondents rated briefing helpfulness 3.25/5 (n=4), overall satisfaction 4.00/5 (n=4), and likelihood to use RunTime again 3.25/5 (n=4). Coaching audio length/timing averaged 4.00/5, but only two respondents tried live coaching. Testers valued new routes, kilometre pace comparisons, and the next-run report suggestions. They also said briefings sometimes read out numbers without adding context, coaching felt generic or was missed when pace increased, and some route information seemed inaccurate. The beta evidence therefore supports further refinement, not a broad claim of AI usefulness.

## 5. Defects, regression evidence, and test readiness

| Finding | Severity / status | Evidence and release implication |
|---|---|---|
| Loop routes sometimes include U-turns, repeated sections, or unexpected detours, and park-only requests are not always followed. | Major — open; follow-up planned before public release | Beta testers reported these route-quality issues. Further physical-device testing should verify loop, point-to-point, and park-only routes from varied starting locations. |
| Turn directions can be incorrect or impossible to follow. Testers also reported difficulty with map zoom, repeated-route visibility, turnaround points, and pause-state feedback. | Major — open; follow-up planned before public release | These issues were reported during beta navigation. Verify turn cues, map controls, and pause/resume feedback in outdoor walk/run checks on multiple Android devices. |
| In case BR-26, the briefing stated that there were no signalized crossings even though the crossing count was unknown. | Major — critical AI quality failure; open | BR-26 failed the pre-set zero-critical-failure criterion. Update the handling of unknown route data and recheck this case and the full briefing set. |
| Live-coaching pace-context fit scored 3.96/5, below the pre-set 4.0/5 target. | AI quality criterion not met; follow-up planned | No critical failures were found in the 40 synthetic scenarios. Only two beta respondents tried live coaching, so real-run feedback remains limited. |
| Route-generation success was 75.4%, below the beta-plan target of 90%. | Operational target not met | 8 of the 15 failures were invalid-input rejections; the remaining 7 were network or server failures. Valid-input success was 86.8% (46/53), also below target. Report both rates. |
| Live-coaching requests failed with server errors in 6 of 17 operations, 5 of them during the beta period (after the 5 Dec coaching update). | Major — open | Testers may miss kilometre coaching. Inspect server logs for Gemini errors and timeouts, add a retry or a rule-based fallback cue, and re-measure the success rate. |
| Route facts (signalized crossings, elevation gain) have not been checked against human-verified ground truth. | Major — open | Beta testers reported route information that seemed inaccurate, and BR-26 involved crossing data. Complete the 8-route ground-truth evaluation against the pre-registered thresholds. |

The [Android Build workflow for the evaluated commit](https://github.com/snuhcs-course/swpp-2026-project-team-16/actions/runs/47629357034) (`ee70976affb30e42d5fbdc6ead1bc1af418574f1`) succeeded and produced an APK artifact.

Iteration 5 regression testing covered more than 1,070 automated backend and Android tests. Reported coverage was 85% overall for the backend, 89.0% for the route algorithm, 84.5% for backend APIs and services, 83.1% for Android ViewModels, and 56.8% for Android data models. Route quality, navigation and map controls, and AI coaching remain priorities for further improvement before a wider release.

## 6. Final readiness assessment and action plan

**Controlled distribution: Conditional Go. Public release: No-Go.**

A versioned APK may be used for a limited, invitation-only follow-up. Public release should wait until the following actions are verified.

| Priority | Action | Verification evidence required |
|---|---|---|
| P1 | Improve loop-route adherence, reduce backtracking, honor park-only requests where the pedestrian network allows, and make repeated segments and turnaround points visible. | Test loop, point-to-point, and park-only requests from varied starting locations on physical devices. Record route traces and whether each request was completed as intended. |
| P1 | Prevent briefings from inventing unknown route facts and improve coaching responses to both faster and slower pace changes. | BR-26 passes without an unsupported claim. Repeat the 40-case human review and review real-run coaching examples. Meet every pre-set human-score threshold with no critical failures. |
| P1 | Verify turn-by-turn cues, pause/resume status, location recentering, and map zoom during safe outdoor use. | Complete predefined walk/run checks on multiple Android devices. Confirm there are no incorrect turn directions in the checked scenarios, and that pause status is clear visually and audibly. |
| P1 | Reassess route-generation failures by classifying invalid-input rejections separately from provider and service failures. | Re-run telemetry using the original beta-plan denominator and ≥90% success target. Also report valid-input success separately, with numerators and denominators for both measures. |
| P2 | In a follow-up beta, collect consented telemetry and record independent task completion and help in a separate, participant-coded observer log. | Report telemetry opt-in coverage and event gaps at the group level. Calculate independent completion and help rates from the observer log; do not link individual telemetry events to participant identities. |
| P2 | Complete privacy, security, and deployment reviews before any public release. | Document review outcomes for telemetry and data retention, account and photo access controls, secret storage, backups, API quotas, rollback, and incident response. |

## 7. Limitations and traceability

The beta survey has four responses and is not statistically representative. Two respondents tried live coaching and two reviewed run reports. Survey answers do not measure independent completion or task duration. The operational telemetry is aggregate and opt-in, and cannot be attributed to beta testers. AI revalidation used synthetic cases.
