# Beta Testing Plan

**Beta period:** 12/7(Mon) – 12/11(Fri) 2026\
**Related document:** GitHub Wiki → Testing Documentation, Section 5 (Alpha & Beta Testing)

## 1. Purpose and scope

This plan evaluates RunTime with runners outside the development team, using their own Android phones and networks with minimal assistance. It focuses on whether runners can complete the route-to-run-to-review flow, whether the AI features are useful in real running situations, and whether the app and its telemetry remain reliable enough for a wider release.

The existing Wiki Testing Documentation, Section 5, contains the detailed alpha rehearsal scenarios and issue severity definitions. This page records the beta-specific objectives, recruitment, procedure, measures, operational plan, and decision criteria. The three class-assigned testers will participate in the 30 November alpha rehearsal and will also test the beta build. Their results will be reported separately from those of the 3–5 personally recruited external runners.

## 2. Beta objectives and evaluation criteria

| **Objective / question**                                                                                                                                       | **Evidence and method**                                                                                                                         | **Target for this beta**                                                                                                                                                                                                                                                                                                                                                                                                           |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **O1. Can target runners independently use the core flow in real conditions?** Generate a route, make or edit a pace plan, track a run, and review the result. | A standardized task log records independent completion, completion with help, non-completion, task time, and visible errors for each core task. Consented telemetry is an aggregate cross-check only. | At least **80% of external beta testers independently complete each of the four core tasks**: route generation, pace planning, run tracking, and run review. No unresolved Blocker remains at beta close. With 3, 4, or 5 external testers, this means at least 3/3, 4/4, or 4/5 independent completions per task, respectively. |
| **O2. Does AI add practical value to planning and running?** Assess the pace plan, route briefing, kilometre coaching, and post-run report. | Short 1–5 usefulness and relevance ratings after use; task-specific human rubric in Section 6; optional concrete examples in the feedback form. | For each AI feature with at least 3 external-runner ratings, target a mean of **4.0/5 or higher**. No observed cue may contain a materially unsafe or contradictory instruction. We will associate human scores with the local participant code, summarize external and class-assigned testers separately, and report class-assigned scores as supplementary observations. |
| **O3. Is the app reliable and observable on testers’ devices and networks?** | Consent-based aggregate dashboard measures, tester reports, and daily Render health checks. Compare aggregate event counts/outcomes with total test attempts. | No unresolved Blocker; all Blocker/Major reports receive a documented triage decision. Target dashboard operation success rates: route generation ≥90%, place search ≥85%, pace planning ≥90%, and run report ≥85%. Target average response times: route generation ≤30 s, place search ≤3 s, pace plan ≤10 s, run report ≤10 s, and live coaching ≤10 s. These are initial operational targets, not guarantees for every request. |

The response-time values are averages from consented telemetry, not percentile guarantees. We will report the numerator, denominator, and missing-data limits alongside every percentage. Independent task completion is measured from the task log, not inferred from telemetry. We will describe the small beta sample as exploratory and will not claim that it is statistically representative of all runners.

## 3. Participants and recruitment

### Class alpha testers

Three class-assigned testers will participate in the 30 November alpha rehearsal to rehearse installation, core scenarios, issue reporting, and telemetry verification. They will also test the beta build. Their observations will be summarized separately from the external beta cohort.

### External beta testers

- **Target:** At least 3 and at most 5 people outside the development team, in addition to the three class-assigned testers. The planned beta cohort is therefore 6–8 testers in total; results from the external runners will be reported separately.
- **Intended users:** University students or working adults who run at least once per week and have access to an Android phone. We will recruit a mix of people who already use a running app and people who mainly use a phone or watch to record runs, where recruitment allows.
- **Recruitment:** We will personally contact and invite 3–5 runners. This is a closed beta, not a public open beta. We will distribute the beta build through an invitation-only APK link or a tester-only store track. We will not use telemetry from unsolicited public downloads as beta-participant results.
- **Recruitment status:** Recruitment is in progress. 2 testers have been confirmed, and outreach continues for the remaining spots.
- **Schedule:** Each tester completes at least one session between 7 and 11 December, at a time and on a safe route of their choosing. The team will review incoming reports daily.

## 4. Distribution and tester requirements

- **Device:** One Android phone running Android 13 (API 33) or later is sufficient. iOS is not supported.
- **Network:** Internet access is required for sign-in, place search, route generation, and AI features. GPS/location permission is required for run tracking. Notification permission may be requested for run-related notifications; it is not required to complete the main test flow unless the current build explicitly requires it.
- **Preparation:** No sample files, model download, or special test data are required. Testers need to install the provided APK and create or use an account.
- **Distribution:** The OneStore submission was rejected and is planned for re-evaluation. For this closed beta, we will use a tester-only store track if available; otherwise, we will distribute a versioned APK through a GitHub Release or another course-approved invitation-only link.
- **Safety:** Testers will use a familiar, public starting point and a safe route, not a home address. They will keep the phone put away while running and review screens or answer surveys only after stopping.

RunTime’s normal account and run features may store information needed to display a saved run or report. This is separate from product telemetry. Before testing, we will tell testers to use a public route and review the app’s in-app data notice. The telemetry events described below exclude precise location, route geometry, place/search text, written plans, credentials, account IDs, and device IDs.

## 5. Beta procedure and feedback

Each beta tester completes at least one end-to-end session, mostly without coaching from the team:

1. Install the beta APK, sign in or create an account, and note the app version and Android version.
2. Search for a public starting place and generate a route. Review the route and its AI briefing.
3. Create or edit a pace plan. Check whether the generated sections and targets match the runner’s stated goal and selected total distance.
4. Start a short, safe run or walk. Try GPS tracking and listen for route guidance and kilometre-based AI coaching. Testers will keep the phone put away while moving.
5. Finish the activity and review the run summary, including the AI post-run report if available.
6. Submit the beta feedback form after the session. A tester may report an issue in the beta group chat at any time.

### Independent completion measurement

All beta testers will receive the same written task prompts and complete the same four core tasks: generate a route, create or edit a pace plan, start and complete a tracked run, and open the run review. A task is **independent** when the tester completes its stated end condition using the app and written prompt without another person explaining a step, suggesting a choice, or operating the phone. Standard Android permission dialogs and the written setup instructions do not count as help. Any verbal, chat, or hands-on assistance during a task makes that task “completed with help.”

For each tester and task, the tester will record one status: **completed independently**, **completed with help**, **not completed**, or **not attempted**. They will also record approximate start and end times and visible errors. The denominator for each external-runner task completion rate is every external beta tester who starts the beta session; a task not attempted or not completed counts as not independently completed. We will report withdrawals or safety-related stops separately. The rate is:

**Independent completion rate per task = external testers who completed that task independently ÷ external testers who started the beta session × 100.**

The task log will use participant codes such as `E01`–`E05` for external testers and `C01`–`C03` for class-assigned testers. These codes will appear only in local task and feedback records, not in telemetry. We will summarize external and class-assigned results separately. Approximate time and help status for testers completing the beta remotely are self-reported; we will label them accordingly. The feedback form will distinguish product bugs from preferences or feature requests.

### Feedback questions

- Was the generated route and pace plan practical for the run you wanted to do? What would you change?
- Was the AI route briefing, coaching, or post-run report relevant and easy to use? Which one helped most, and why?
- Compared with the running app you normally use (if any), what felt more useful or less useful in RunTime?
- How satisfied were you overall (1–5)? What one change would most increase your likelihood of using RunTime again?
- Did anything fail, feel confusing, or seem unsafe? Please describe the steps and expected versus actual behavior. The form will ask testers not to include a home address or other sensitive personal information.

## 6. AI feature quality evaluation

AI quality is evaluated separately from whether an API request succeeded. The telemetry dashboard can show feature outcomes and elapsed time, but it cannot determine whether generated content is correct or helpful. We will use tester ratings and a small human review rubric.

| **AI feature**              | **Review dimensions (score each 1–5)**                                                                                                                                   | **Failure examples to record**                                                                                                                         |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Route briefing**          | Grounded in the generated route information; clear and concise; useful before starting.                                                                                  | Mentions a feature not present in the route; omits or misstates relevant route information; generic or confusing text.                                 |
| **Pace plan**               | Preserves the selected total distance; divides the runner’s request into understandable sections; assigns targets consistent with the request; editable result is clear. | Segment distances do not add up to the selected total; requested interval is missed; contradictory or implausible targets.                             |
| **Live kilometre coaching** | Uses recent split pace and the next section’s target; uses upcoming hill information when relevant; gives one concise, actionable, voice-friendly suggestion.            | Advice conflicts with the supplied pace plan; ignores relevant context; gives an unsafe or contradictory instruction; is too long or arrives too late. |
| **Post-run AI report**      | Reflects the recorded run and plan; separates observed facts from suggestions; gives a relevant and actionable next step.                                                | Invents performance details; contradicts the recorded run; gives a generic or unsuitable recommendation.                                               |

1 = unusable/wrong, 2 = mostly unhelpful, 3 = partly useful, 4 = useful with minor issues, and 5 = clear and useful as-is. A serious factual contradiction or unsafe instruction will be recorded separately as a critical issue regardless of the average score. Two team members will review the same de-identified outputs and discuss scoring disagreements.

The team has a 15-case synthetic preview set for live coaching. We will run these cases as a pre-beta regression check and record beta observations in the human review log. Synthetic cases will supplement, not replace, real-run feedback. We will count API timeouts and failures separately from content-quality scores.

## 7. Telemetry and instrumentation plan

Telemetry is optional and consent-based. A tester who declines can still use the app and submit feedback. Only opted-in events are uploaded. Events are queued on the device when offline and sent in batches to the backend telemetry endpoint. Accepted records are stored in the backend telemetry event table and shown in aggregate at `/telemetry/dashboard/`; access requires a Django account with `is_staff=True` and a web login session. The app’s user login does not grant dashboard access. Before alpha, the Render owner will ensure that the team member reviewing telemetry has access to a staff-enabled Django account.

| **Event**           | **What it measures**                                                                              | **Beta check / interpretation**                                                                                                                                                                                           |
| ------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `app_session`       | An opted-in app process/session start, with app version.                                          | Denominator for the dashboard’s ANR proxy; it is not a count of unique people.                                                                                                                                            |
| `authentication`    | Sign-in/sign-up attempt outcome and duration.                                                     | Compare event counts and outcomes with observed attempts; credentials are excluded from telemetry.                                                                                                                       |
| `place_search`      | Place search outcome and duration.                                                                | Feature usage and latency; search terms and place names are excluded.                                                                                                                                                     |
| `route_generation`  | Route generation operation outcome and duration.                                                  | Feature usage, success rate, and latency. The current event covers the route-generation flow; it does not isolate the AI briefing’s own latency. Review briefing quality with the human rubric.                           |
| `pace_plan`         | Pace-plan request outcome and duration.                                                           | Feature usage, success rate, and latency; plan text is excluded. Review plan correctness with the human rubric.                                                                                                           |
| `run_session`       | Run-session started/completed/failed outcome and duration where available.                        | Compare completion counts with the tester’s task sheet; no GPS or route geometry is sent.                                                                                                                                 |
| `live_run_coaching` | Live coaching request outcome and duration.                                                       | Check started/succeeded/failed counts and response time; evaluate the spoken advice separately with the human rubric.                                                                                                     |
| `run_report`        | Run-report operation outcome and duration.                                                        | Feature usage, success rate, and latency; evaluate report content separately.                                                                                                                                             |
| `app_crash`         | A recorded uncaught app crash signal and app version, without message or stack trace.             | Review aggregate crash count by version. It is not a complete native crash/ANR monitoring service.                                                                                                                        |
| `app_anr`           | An Android-reported app-not-responding/process-exit signal, when available on a later app launch. | Dashboard target is below 1%; current rate is an approximate `app_anr` count divided by opted-in `app_session` starts, not an exact percentage of unique sessions affected. Reports may be delayed until the next launch. |

The telemetry schema does not include a device ID, participant code, or session ID. Therefore, when multiple testers opt in, dashboard events cannot be attributed to an individual tester or separated by tester cohort. We will not add an identifier to telemetry for this beta. The dashboard will be used only for aggregate feature usage, success/failure counts, response times, and app health. We will not match an event or dashboard row to a participant code.

The allowed telemetry payload is limited to event name, outcome, duration, coarse failure category, and app version. It excludes account identifiers, device IDs, participant codes, session IDs, GPS/route coordinates, place names/search text, written plans, credentials, crash messages, and stack traces. Standard hosting logs may contain ordinary connection metadata such as IP addresses; the team will not use those logs to identify testers for product analytics.

The team will record telemetry consent status on the local participant task sheet, not infer the number of consenting people from `app_session` counts. Participant codes will be used only in the local task log and human AI-review log. Contact details will not be included in evaluation records. Because telemetry has no tester identifier, independent completion, help status, and tester-level task times will come from the standardized participant-coded task log and post-test form, not from the dashboard.

**Metrics:**

- Feature usage = count of `started` events for the feature.
- Operation success rate = `succeeded / (succeeded + failed) × 100`; show the counts as well as the percentage.
- Average response time = mean `duration_ms` for the relevant operation events with a recorded duration. It is not a p95 measure.
- Run completion ratio = completed run-session events divided by started run-session events, where both are available.
- ANR proxy = recorded `app_anr` events divided by opted-in `app_session` starts. Label it as a proxy because it is delayed, consent-limited, and not session-linked.

### Alpha telemetry rehearsal before beta

The 30 November alpha is the required rehearsal for the beta telemetry workflow:

1. We will record the build version and commit. We will invite alpha testers to opt in without pressure and retain a non-opt-in path for all testers.
2. We will complete the alpha scenarios in Testing Documentation Section 5, including at least one live kilometre coaching request and one completed run report.
3. After the app is online, we will verify that `live_run_coaching` appears with the expected outcome and duration. We will also check the expected `authentication`, `place_search`, `route_generation`, `pace_plan`, `run_session`, and `run_report` events.
4. We will confirm events appear in the staff dashboard and compare counts/outcomes with the observer sheet. We will check that event payloads contain no prohibited values. We will not deliberately crash or freeze a tester’s phone to generate crash/ANR data.
5. We will record missing, duplicated, delayed, or incorrect events as telemetry issues. The Render owner will deploy the telemetry migration and dashboard template before this check and confirm that the dashboard loads successfully.

## 8. Server operation, failover, and AI API capacity

- **Service owner:** Lee Yewon, who has access to the Render account.
- **Monitoring:** We will configure an UptimeRobot health check and Render alerts before beta. Lee Yewon will check service health at least once per day from 7–11 December and whenever an outage is reported.
- **Pre-beta readiness:** Lee Yewon will deploy the beta backend, run pending Django migrations, confirm the telemetry dashboard loads, and smoke-test sign-in, place search, route generation, and the AI endpoints. The team will create and verify a database backup before beta.
- **Recovery:** Lee Yewon will restart the affected Render service. If that does not restore service, Lee Yewon will redeploy or roll back to the most recent known-good commit and verify sign-in, place search, and route generation before announcing recovery.
- **Tester notification:** The team will create a beta group chat/open chat before 7 December and use it to announce outages, workarounds, recovery, and APK updates.
- **LLM provider and quota:** The current backend source uses Google Gemini through `GOOGLE_API_KEY`. Before beta, Lee Yewon will confirm the deployed key’s plan, model-specific rate limits, and remaining quota in the provider console. The team will estimate demand from the route/briefing, pace-plan, live-coaching, and post-run report calls expected from the 3–5 external testers and will not assume a free-tier quota without checking. The team will monitor provider quota/errors during beta and record throttling or timeouts. No GPU or on-device model download is required.
- **Application API throttles:** The backend limits live-coaching requests to 12 per minute per user or client IP, and telemetry uploads to 20 requests per minute. These limits apply to app endpoints and are separate from the Gemini account’s provider quota and weekly cost.

## 9. Bug triage and release decision

We will use the same severity levels as the alpha plan:

- **Blocker:** A core task cannot be completed or the app cannot be used.
- **Major:** A core task needs a workaround or produces a materially misleading result.
- **Minor:** The task works, but the experience is confusing or inconvenient.
- **Cosmetic:** Visual or wording issue that does not prevent task completion.

The team will review feedback at least once per day. We will track each reproducible issue with device model, Android version, app version, steps, expected behavior, and actual behavior. The report form will not request sensitive information. Blocker and Major issues will receive a recorded decision and retest before release: verified fix, documented workaround, or explicit deferral with rationale. We will close an issue only after checking the reported steps against a build.

At beta close, the team will summarize participant count, task completion and help rates for each of the four core tasks, issue counts by severity, the number of testers who opted in (from the local task sheet), aggregate telemetry counts and event gaps, response-time/success metrics with denominators, AI rubric scores and failure examples, and the release decision. The report will clearly separate observed results from targets and note that the small convenience sample is not statistically representative.

## 10. Change log

| **Version** | **Date**         | **Change**                                                                                                      | **Updated by** |
| ----------- | ---------------- | --------------------------------------------------------------------------------------------------------------- | -------------- |
| 1.0         | 27 November 2026 | Initial beta plan based on the Beta Testing Plan Guidelines and the team Wiki Testing Documentation, Section 5. | Soonyoung Park |
| 1.1         | 29 November 2026 | Defined participant-coded task logs for independent completion, aligned the 80% criterion across all four core tasks, and documented that telemetry remains aggregate without device or session IDs. | Soonyoung Park |
