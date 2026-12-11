# RunTime Release Readiness Report

**Team:** 16 — Yewon Lee, Soonyoung Park  
**Report date:** 12 December 2026  
**Beta period:** 7–11 December 2026  
**Evaluated build:** Iteration 5 beta APK  
**Commit SHA:** [`ee70976affb30e42d5fbdc6ead1bc1af418574f1`](https://github.com/snuhcs-course/swpp-2026-project-team-16/commit/ee70976affb30e42d5fbdc6ead1bc1af418574f1)  
**Decision:** **Conditional Go for controlled, invitation-only distribution; No-Go for public release**

## 1. Executive summary and release decision

RunTime completed Iteration 5 UAT, an in-class alpha with three testers, post-tuning AI revalidation, and an external beta survey with four respondents. Results from UAT, alpha, AI validation, and beta are summarized in the [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-16/wiki/Testing-Documentation).

Testing identified loop-route quality issues, unreliable turn cues and limited map control, one critical factual error in AI briefing (BR-26), live-coaching pace-context fit below its 4.0/5 target (3.96/5), and route-generation success below its 90% target (70.6%).

The evaluated Iteration 5 beta APK was built from commit [`ee70976affb30e42d5fbdc6ead1bc1af418574f1`](https://github.com/snuhcs-course/swpp-2026-project-team-16/commit/ee70976affb30e42d5fbdc6ead1bc1af418574f1), and its [Android Build workflow](https://github.com/snuhcs-course/swpp-2026-project-team-16/actions/runs/47629357034) succeeded. **RunTime is conditionally ready for limited, invitation-only distribution. Public release should wait until the route, navigation, and AI quality priorities identified during testing have been addressed and verified.**

## 2. Evaluation scope and evidence

| Evidence | Observed result | Scope and interpretation |
|---|---|---|
| [Cycle 2 UAT](https://github.com/snuhcs-course/swpp-2026-project-team-16/wiki/Testing-Documentation#cycle-2-uat-review-november-16-23-2026) | 66 accepted, 2 rejected, and 106 not tested across 174 participant-step entries; 97.1% acceptance among attempted entries; 94.1% comment-aware acceptance; satisfaction 4.74/5 | Two participant sheets; 39.1% of planned entries were attempted. Outdoor GPS scenarios were difficult to run in class. |
| [Alpha results](https://github.com/snuhcs-course/swpp-2026-project-team-16/wiki/Testing-Documentation#alpha-results), 30 Nov 2026 | 3 testers; 15/15 scenario attempts complete; 14 without help; SUS 82.5/100 | Limited evidence for outdoor GPS tracking, live coaching, and real-run reports. Alpha used commit `21115e0b9a24b3f4c2dd7cc64d972171567678e6`. |
| [Post-tuning AI validation](https://github.com/snuhcs-course/swpp-2026-project-team-16/wiki/Testing-Documentation#iteration-5-post-tuning-revalidation-2026-12-11) | 100 pace-plan cases; 40 briefing cases; 40 coaching scenarios; two human reviewers and an LLM judge for briefing and coaching | Synthetic controlled evaluation using the implementation at the evaluated commit. |
| [Beta survey results](https://github.com/snuhcs-course/swpp-2026-project-team-16/wiki/Testing-Documentation#beta-results), 7–11 Dec 2026 | 4 responses; overall satisfaction 4.00/5; likelihood to use RunTime again 3.25/5 | Self-reported sample; survey did not measure independent task completion or task duration. Two respondents tried live coaching and two reviewed run reports. |
| Operational telemetry, cumulative since 12 Sep | 37 opted-in sessions; 282 events; 0 reported crashes; 0.0% ANR proxy | Aggregate across the reporting period; telemetry does not identify or isolate beta participants. Values are from the Iteration 5 poster, “Testing and Evaluation Results.” |
| [Automated test and coverage results](https://github.com/snuhcs-course/swpp-2026-project-team-16/wiki/Testing-Documentation) | More than 1,070 backend and Android automated tests; backend overall coverage 85%; route algorithm 89.0%; backend API/services 84.5%; Android ViewModel 83.1%; Android data models 56.8% | Iteration 5 regression and coverage summary. The evaluated Android build workflow is linked above. |

## 3. Quantitative telemetry analysis

The [Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-16/wiki/RunTime-Beta-Testing-Plan) defines operation success as `succeeded / (succeeded + failed)` and response time as the mean recorded duration. These figures are cumulative operational telemetry, not beta-only measurements. Use counts represent operations, not unique people.

| Feature | Uses | Observed success | Beta-plan target | Mean response | Response target | Assessment |
|---|---:|---:|---:|---:|---:|---|
| Route generation | 34 | 70.6% | ≥90% | 8.2 s | ≤30 s | Below the success target. Six of ten failures were attributed to invalid input, including requests below 0.5 km. The overall rate remains below target. |
| Place search | 21 | 100% | ≥85% | 0.54 s | ≤3 s | Meets both targets in this sample. |
| Pace planning | 3 | 100% | ≥90% | 6.8 s | ≤10 s | Meets both targets; only three operations were recorded. |
| Run report | 13 | 100% | ≥85% | 7.6 s | ≤10 s | Meets both targets in this sample. |
| Live coaching | 9 | 55.6% | No success-rate target | 5.7 s | ≤10 s | Mean latency meets the target. Four server errors occurred before the 2 and 5 Dec fixes; the cumulative data do not separate post-fix beta performance. |
| Authentication | 30 | 50.0% | No success-rate target | 0.48 s | ≤5 s | All 15 failed attempts were wrong-password inputs. |
| Run sessions | 18 | 17 completed | No numeric target | — | — | 94.4% completion ratio. Events cannot be attributed to survey respondents. |

The cumulative telemetry records zero crashes and a 0.0% ANR proxy against the beta plan’s `<1%` goal. The ANR rate is a delayed, consent-limited proxy based on app-process records divided by opted-in app-session starts; it is not a complete native crash/ANR rate. Since telemetry is aggregated, these figures describe overall product operation and cannot be attributed to beta participants.

## 4. AI quality and user value

### Controlled validation against pre-set criteria

| Feature | Pre-set criterion | Result | Assessment |
|---|---|---|---|
| Pace planning | Preserve distance and pace range; segment-count pass ≥85%; boundaries within 100 m ≥85%; segment pace within ±15 s/km ≥90%; each intent ≥80% | 100/100 cases passed every automated check. Median latency 3.36 s; p95 5.60 s. | Meets the criteria in the 100 synthetic cases. |
| AI briefing | Human mean ≥4.0/5 for factual grounding, route coverage, actionability, and spoken clarity; zero critical failures | Human overall mean 4.58/5; dimension means 4.75, 4.54, 4.45, and 4.60. BR-26 was a critical failure: output stated there were no signalized crossings although the input count was unknown. | Dimension means meet target; the zero-critical-failure criterion does not. Unknown route data must not be presented as a count of zero. |
| Live coaching | Human mean ≥4.0/5 for pace-context fit, priority alignment, actionability/safety, and spoken clarity; zero critical failures | Human overall mean 4.27/5; dimension means 3.96, 4.39, 4.04, and 4.70. Zero critical failures in 40 scenarios. No pace-format errors; hill cues appeared in all 8 uphill cases. | No critical failures in the test set, but pace-context fit is below target. Synthetic results do not establish outdoor reliability. |

After coaching prompt and response-handling changes, the live-coaching human mean increased from 3.95 to 4.27/5, and pace-context fit increased from 3.30 to 3.96/5. Briefing was not changed as part of coaching tuning; its human mean increase from 4.31 to 4.58/5 is a comparison between evaluation runs, not an effect of the coaching changes. The AI judge mean was 4.86 for briefing and 4.66 for coaching, higher than the human means. Its rank correlation with human scores varied by dimension and was undefined for coaching spoken clarity because it assigned 5/5 to all cases. Human review remains necessary. Detailed methods and rubric results are in the [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-16/wiki/Testing-Documentation#iteration-5-post-tuning-revalidation-2026-12-11).

### Beta user feedback

The four respondents rated briefing helpfulness 3.25/5, overall satisfaction 4.00/5, and likelihood to use RunTime again 3.25/5. Coaching audio length and timing averaged 4.00/5, but only two respondents tried live coaching. Testers valued new routes, kilometre pace comparisons, and next-run report suggestions. They also said briefings sometimes read route numbers without adding context, coaching felt generic or was missed when pace increased, and some route information seemed inaccurate. These results point to useful features as well as clear areas for refinement; the small sample does not support a general claim of AI usefulness.

## 5. Defects, regression evidence, and test readiness

| Finding | Severity / status | Evidence and release implication |
|---|---|---|
| Loop routes sometimes include U-turns, repeated sections, or unexpected detours, and park-only requests are not always followed. | Major — open; follow-up planned before public release | Beta testers reported these route-quality issues. PR #100 added the 0.5 km minimum, route regeneration, and a road-reuse penalty. Beta feedback still identifies route-quality issues that need further verification and improvement. Verify loop, point-to-point, and park-only routes from varied starts on physical devices. |
| Turn directions can be incorrect or impossible to follow. Testers also reported difficulty with map zoom, repeated-route visibility, turnaround points, and pause-state feedback. | Major — open; follow-up planned before public release | Reported during beta navigation. Verify turn cues, map controls, and pause/resume feedback in outdoor walk/run checks on multiple Android devices. |
| In case BR-26, the briefing said there were no signalized crossings although the crossing count was unknown. | Major — critical AI quality failure; open | BR-26 failed the pre-set zero-critical-failure criterion. Update handling of unknown route data and recheck this case and the full briefing set. |
| Live-coaching pace-context fit scored 3.96/5, below the pre-set 4.0/5 target. | AI quality criterion not met; follow-up planned | No critical failures were found in 40 synthetic scenarios. Only two beta respondents tried live coaching, so real-run evidence is limited. |
| Route-generation success was 70.6%, below the beta-plan target of 90%. | Operational target not met | Six of ten failures were attributed to invalid inputs, including requests below 0.5 km. Keep the original overall success rate and classify input rejections separately from provider/service failures. |

Iteration 5 regression testing covered more than 1,070 automated backend and Android tests. Coverage was 85% overall for the backend, 89.0% for the route algorithm, 84.5% for backend APIs and services, 83.1% for Android ViewModels, and 56.8% for Android data models. The [Android Build workflow for the evaluated commit](https://github.com/snuhcs-course/swpp-2026-project-team-16/actions/runs/47629357034) succeeded and produced an APK artifact. The route, navigation, and AI findings above remain priorities for verification before public release.

## 6. Final readiness assessment and action plan

**Controlled distribution: Conditional Go. Public release: No-Go.** The evaluated Android build is identified by its commit SHA and passed the Android Build workflow. Controlled distribution is appropriate for continued, invitation-only evaluation. Public release should wait until the route, navigation, AI-quality, and telemetry follow-up actions below have been verified.

| Priority | Action | Verification evidence required |
|---|---|---|
| P1 | Improve loop-route adherence, reduce backtracking, honor park-only requests where the pedestrian network allows, and make repeated segments and turnaround points visible. | Test loop, point-to-point, and park-only requests from varied starting locations on physical devices. Record route traces and whether each request was completed as intended. |
| P1 | Prevent briefings from inventing unknown route facts and improve coaching responses to both faster and slower pace changes. | BR-26 passes without an unsupported claim. Repeat the 40-case human review and review real-run coaching examples. Meet every pre-set human-score threshold with no critical failures. |
| P1 | Verify turn-by-turn cues, pause/resume status, location recentering, and map zoom during safe outdoor use. | Complete predefined walk/run checks on multiple Android devices. Confirm there are no incorrect turn directions in the checked scenarios and that pause status is clear visually and audibly. |
| P1 | Reassess route-generation failures by classifying invalid-input rejections separately from provider and service failures. | Re-run telemetry using the original beta-plan denominator and ≥90% success target. Report valid-input success separately, with numerators and denominators for both measures. |
| P2 | In a follow-up beta, collect consented telemetry and record independent task completion and help in a separate, participant-coded observer log. | Report telemetry opt-in coverage and event gaps at the group level. Calculate independent completion and help rates from the observer log; do not link individual telemetry events to participant identities. |
| P2 | Complete privacy, security, and deployment reviews before any public release. | Document review outcomes for telemetry and data retention, account and photo access controls, secret storage, backups, API quotas, rollback, and incident response. |

## 7. Limitations

The beta survey had four respondents and is not statistically representative. Two respondents tried live coaching and two reviewed run reports. Survey responses record self-reported use, not independently observed task completion or task duration. Operational telemetry is opt-in and aggregated across the reporting period, so it cannot be attributed to beta participants. AI revalidation used synthetic cases; its results do not establish real-run performance. These limitations support a conditional decision for controlled distribution and make the follow-up verification in Section 6 necessary before public release.

### Supporting records

- [RunTime Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-16/wiki/RunTime-Beta-Testing-Plan)
- [Testing Documentation — UAT, alpha, AI validation, and beta results](https://github.com/snuhcs-course/swpp-2026-project-team-16/wiki/Testing-Documentation)
- [Evaluated commit](https://github.com/snuhcs-course/swpp-2026-project-team-16/commit/ee70976affb30e42d5fbdc6ead1bc1af418574f1)
- [Android Build workflow and APK artifact](https://github.com/snuhcs-course/swpp-2026-project-team-16/actions/runs/47629357034)
- [PR #100: minimum route distance, route regeneration, and route-reuse penalty](https://github.com/snuhcs-course/swpp-2026-project-team-16/pull/100)
- Iteration 5 poster, slide “Testing and Evaluation Results” (telemetry and final coverage snapshot)
