**Tools used:** ChatGPT (SoonYoung Park), Claude Code (Yewon Lee)

## 1. Where AI was used

AI was used to write most of the code in Iteration 4 (PRs #47–#74, merged into `iteration-4-demo`). The team decided the features, the rules, and the scope, and checked the results with unit tests, emulator runs, and physical-device runs.

- **Run guidance and tracking**: PRs #48, #59, #63, #68, #72, #73
  - Off-route detection with a warning banner, the runner's trail, and rejoining anywhere on the route.
  - Free runs, the Free / Route modes, and the round Run tab in the center.
  - Auto-pause, a map that follows and rotates with the runner, and keeping the run going after leaving the run screen.
  - Pace maker (pace range, pace sections, slow/fast alerts) and spoken cues for turns, U-turns, hills, the finish, and each kilometer.
  - Fixes after physical-device runs: GPS-accuracy-aware off-route thresholds, slow-alert rules, and the pace chart.

- **Run coaching with the LLM**: PRs #49, #63, #72, #73
  - Running style, a run plan from a goal sentence, a run report that compares splits with the plan, and a next-run recommendation.
  - The numbers are computed in code. Gemini only writes the plan fields, the coach comment, and the recommendation, with rule-based fallbacks.

- **Social features**: PRs #50, #51, #52, #53, #58
  - Private groups, user profiles, follow and "Following" filters, invites for mutual followers, unique nicknames.
  - In-app and FCM push notifications with per-type settings, and account deletion.

- **Daily-use features**: PRs #54, #55, #56, #57, #60, #61, #62
  - Running calendar, weather and fine-dust briefing, personalized and popular route sorts with post-run ratings.
  - Challenge tab with goals, streaks, personal bests, and 24 lifetime quests.

- **Deployment, sign-in, search, and settings**: PRs #64–#67, #69–#71, #74
  - Render deployment with PostgreSQL and the prebuilt Seoul street graph.
  - Sign-up with Google, one Route mode with an optional destination, Google Places for English place search.
  - Settings with theme, language, and log out; the notification bell on the main tabs.
  - Opt-in anonymous telemetry with a staff dashboard.

- **Documentation and testing**: wiki pages (Design Documentation, Requirements & Specifications, meeting logs), the testing progress summary, and the UAT sheet.

## 2. Prompt history

### SoonYoung Park (ChatGPT)

SoonYoung's PRs record the decisions made by SoonYoung and the work done by ChatGPT. The exact prompts were not recorded.

- PR #47, "Change minSdk (34 -> 33)"
  - A one-line change, made without AI.

- PR #63, "Improve some problems with run plan and navigation tracking"
  - Decided: the distance selected in the app stays the total distance, even if the goal text mentions shorter intervals. Auto-pause below 0.5 km/h for 3 s and resume at 1 km/h or faster for 2 s. Keep the off-route warning without making a new route.
  - ChatGPT: updated the backend prompt and plan logic, added the auto-pause controller, changed the map camera to follow and rotate with the runner, let route matching recognize a rejoin behind the last progress, and added tests.

- PR #72, "Add pace planning and voice run guidance"
  - Decided: the pace maker is optional. The runner can edit pace sections made from the goal text. Each slow or fast alert plays once per section. Voice guidance during the run is rule-based, and AI coaching at each kilometer is deferred.
  - ChatGPT: added pace range and alert controls, editable pace sections, pace alerts in run tracking, spoken turn, uphill, route status, finish, and kilometer cues, and backend and Android tests.

- PR #73, "Improve pace guidance and running feedback"
  - Decided (after a physical-device run): a pace range of 2:00–10:00 /km in 10-second steps, no slow alerts below 3 km/h, one slow and one fast alert per section, pace alerts in free runs, and fewer off-route warnings caused by GPS uncertainty.
  - ChatGPT: updated the slider, alert rules, and free-run settings, changed the backend prompt so it does not name a run type the runner did not ask for, added U-turn guidance, route arrows, and a lighter color for the completed route, reworked the report's pace chart, and updated tests.

- PR #74, "Add consent-based telemetry and staff dashboard"
  - Decided: measure the main flows with aggregate events, ask for consent first and keep telemetry off until the user allows it, collect no account, location, search text, plans, or crash details, and use initial success and latency targets.
  - ChatGPT: added the consent dialog, the Settings switch, the local event queue, Android events, the Django model, validation, rate limit, dashboard, retention command, and tests.

### Yewon Lee (Claude Code)

The prompts below are translated from Korean.

- PR #48, "Add off-route detection with warning banner and runner trail on map"
  - "Create a new iteration-4-demo branch identical to iteration-3-demo, branch off from it, and add off-route detection and return guidance. Just show the original route and indicate that the runner is going the wrong way. Even when they go off route, keep tracking their current position on the map properly."
  - "You have to open the PR against iteration-4-demo."
  - "Did you actually implement the off-route banner, the trail line of the run, and the marker color change?"

- PR #49, "Add running style, goal-based run plan, post-run report and next run recommendation"
  - "For the extra LLM use we agreed on: get the user's preferred running style; before a run, ask how they want to run; after the run, produce a report (with graphs) on the gap between what they actually ran and their goal; and if they did a 5 km recovery run, give a running recommendation based on that. Show me a preview of the report too."
  - "'Numbers are computed in code, the LLM only writes comments' and 'add per-km split recording': are these two actually done? And is the report shown inside the app now?"
  - "The middle-dot fix should be a change on the new llm-run-coach branch and committed there."

- PR #50, "Add private running groups that need a password to join"
  - "I want to add secret running groups (joinable with a password). When creating a group, the user should choose public or private up front. Do it on a new branch."

- PR #51, "Add user profiles, follow and following filters for routes, groups and posts"
  - "I'm thinking of building either a friend-request feature or a follow/following feature. Friends would let you invite friends to running groups; follow/following has the advantage that you can keep up with the running routes and posts of people you follow. Which is better to build?"
  - "Then build it that way. Don't show anonymous posts."

- PR #52, "Let members invite mutual followers to running groups"
  - "I need it." (accepting the AI's suggestion to let members invite mutual followers)

- PR #53, "Add push notifications, notification settings and account deletion"
  - "I want push notifications: notify on new followers, group invites, likes and comments on posts, and so on. They should integrate with the phone's system notifications. I also want a settings screen where users can turn each type of push notification on or off. Account deletion in settings would be nice too."
  - "Tell me exactly, one by one, what I need to do." (Firebase setup)

- PR #54, "Add running calendar tab with daily distance and joined group runs"
  - "I want a running calendar as its own tab, left of Community. Show the month Sunday to Saturday; on days the user ran, fill the date with a lime circle whose shade depends on distance. Put a legend at the bottom. If the user joined a running-group event, show it on the calendar too."
  - "Use 5 km, 10 km and 20 km as the thresholds."

- PR #55, "Add weather and fine dust briefing cards to the calendar tab"
  - "I also want a weather and fine-dust briefing. Two boxes side by side at the very top of the calendar would be good."

- PR #56, "Add personalized and popular route sorts with post-run ratings"
  - "I also want rating-based personalization: adjust weights per user from post-run star ratings when browsing routes in the Community tab. I want a popularity sort and a recommended sort; for the recommended sort, recommend based on location, ratings, etc. If ML isn't really needed, you don't have to use it."

- PR #57, "Show weather immediately from last known location and a local cache"
  - "The weather and fine dust don't show up?" (found while testing on the emulator)

- PR #58, "Move follow counts into the profile card and require unique nicknames"
  - "Follow/following are too small and down at the bottom. Move them inside the profile box. Also make nicknames unique, and let users set a nickname at sign-up."
  - "Did you actually implement the logic that keeps nicknames from overlapping?" (asked the next day)

- PR #59, "Add free runs with guidance modes and a centered run tab"
  - "I also want a feature like other running apps where you don't follow our generated route and just run freely: tracking starts at Start, and at Stop the route so far is saved and can be shared. But I worry our main feature, route generation, will feel like a sub-feature. How should I handle this? Give me ideas only first, no implementation."
  - "I'll go with that, but is there another tab we could add? I want to put the run tab in the center."

- PR #60, "Add challenge tab with distance goals, streaks, personal bests and badges"
  - "I already merged the PR, so just create a new branch from iteration-4-demo and work there." (rejecting the AI's plan to build on an unmerged branch)

- PR #61, "Replace the run tab's grey ripple with a round green glow"
  - "Right now pressing the Run tab button shows an oval grey shadow around it; make it a circular dark-green glow instead."

- PR #62, "Turn badges into lifetime quests"
  - "I want to make challenges: running 3 days in a row, running every week, trying a group run, etc. Could be badges, or a bit like a to-do list."
  - "Only lifetime quests. A badge once you've run with a running group at least once ever. A badge if you've ever run 3 days in a row." (rejecting the AI's proposed weekly and monthly quests)

- PR #64, "Add Render deployment config"
  - "The backend currently runs on a home server; I want to switch to Render. Walk me through what I need to do step by step, and you change all the code."

- PR #65, "Load Seoul street graph on Render"
  - "I want this." (accepting the AI's note that, without the Seoul street graph on Render, route generation falls back to the slower Overpass API)
  - "I've done everything. Can you test whether the server comes up properly?"

- PR #66, "Let new users sign up with Google"
  - "Google login doesn't work? Shouldn't sign-up also work through Google? Sign-up asks me to enter email, name, and everything."

- PR #67, "Merge Distance and Destination into one Route mode"
  - "What's the difference between Distance mode and Destination mode in Run?"
  - "Just merge them into one. The destination is optional anyway: if no destination is entered, it's Distance mode, and if one is entered, it's Destination mode."

- PR #68, "Keep the run going when leaving the run screen"
  - "After starting, I want an X button so the user can look at other screens. The run should not reset or stop. I also want a Pause button to pause the run and an End button to stop it completely."
  - "Fix the notification-bar issue you mentioned." (the run notification opened a new app instance)

- PR #69, "Use Google Places for English place search and current location"
  - "Place-search autocomplete takes too long. I want to fix this some way other than caching; I want to solve it at the root."
  - "Then let's switch to a place API that supports English, only when the app is in English."
  - "Also change 'fill start from current location' to Google."

- PR #70, "Move log out, theme and language into Settings and add the bell to main tabs"
  - "On My Page, remove the account button at the top right and add a Log out button inside Settings. Same for the light/dark button. Also remove the notification button from My Page and put a notification button at the top right of the Calendar, Community and Challenge tabs."
  - "Put the language button inside Settings too."

- PR #71, "Use dropdowns in settings and show zero for missing personal bests"
  - "When I select 'System default', the text and the check mark get cut off. Instead of three side-by-side buttons, can it be a toggle? Make it as wide as the screen." (the AI used a full-width dropdown, because a toggle cannot hold three options)
  - "For personal bests, show 0 plus the unit instead of the text 'None yet'."
  - "There's no PR up? And #70 already existed." (catching that the AI had pushed to a merged branch)

- Other prompts (not tied to a PR)
  - "Tell me how each of these was resolved." (with the team's list of field-test issues)
  - "Update the Design document and tell me what actually changed."
  - "I put team16-iter4-uat-2.xlsx in the root. Remove or fix what doesn't match our app, and add features we have that aren't listed."

## 3. What AI did well

- It turned feature ideas into working code across the Android app and the backend quickly, usually with unit tests in the same PR.
- It was useful for design questions before coding: friend requests vs. follow (PR #51), where to put free runs without hiding route generation (PR #59), and whether the recommendation needed ML (PR #56).
- It kept the LLM in a limited role. Run plans and reports compute the numbers in code and use the LLM only for text and plan fields, with rule-based fallbacks when the LLM fails.
- It found root causes rather than workarounds. Slow English search was caused by Gemini translation in the request path, so the fix was a different place API, not a cache (PR #69). The weather card was slow because it waited for a fresh location (PR #57).
- It handled code and configuration for deployment (Render, PostgreSQL, the Seoul street graph from a GitHub release) while the team did the dashboard steps.

## 4. What we had to check or correct

- **Claims of "done" needed checking.** For PR #49, the AI first said the report was done, but per-km splits did not exist yet and the report was only an HTML mockup. For PR #57, the PR description said the change was checked on the emulator when only server response times were measured. We now ask whether each feature was checked on a device, and PR descriptions say what was not checked.
- **Git mistakes.** The AI planned to commit to an already-merged branch (PR #49), to build on an unmerged branch (PR #60), and pushed two commits to the merged PR #70 branch, which were then moved to PR #71. The AI now checks whether a PR is merged before pushing.
- **Scope was narrowed by the team.** The team rejected weekly and monthly quests (PR #62), merged the two route modes (PR #67), and chose Google Places for English only instead of caching or showing Korean results first (PR #69).
- **Real devices found what tests did not.** GPS noise, false off-route warnings, slow-pace alerts at crossings, and run type labels the runner did not ask for were found only in physical-device runs (PRs #63, #73). Emulator runs found the missing weather card (PR #57) and the missing Google sign-up (PR #66).
- **Team rules had to be enforced.** The AI added a "Generated with Claude Code" line to PR #71, which goes against the team's no-attribution rule, and removed it.
