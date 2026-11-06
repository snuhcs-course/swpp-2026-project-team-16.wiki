


**Tools used:** ChatGPT (SoonYoung Park), Claude Code (Yewon)

## 1. Where AI was actually used

The AI work in Iteration 3 was real, but it was focused and feature-specific. The PR evidence shows AI was used in these concrete areas:

- **Run tracking and route guidance**: PR #29
  - Match the runner’s location to the generated route.
  - Detect off-route status.
  - Show simple visual turn prompts based on route bends.
  - Keep tracking in the Android app using Android location updates.

- **Community and route sharing**: PR #30
  - Build a Community tab and route-sharing flow.
  - Design the shared-route API, models, screens, and tests.
  - Keep the “Run this route” and “Save” actions separate.

- **Reviews on shared routes**: PR #31
  - Add star ratings and comments.
  - Support one review per person, sorting by latest/rating/count, editing and deleting your own review.
  - Build API, model, migration, app screens, and tests.

- **Preference-aware route generation**: PR #32
  - Map user preferences to route-scoring multipliers.
  - Keep natural-language input optional.
  - Offer numbered, multi-select options alongside LLM preference mapping.
  - Use Gemini with fallback to option-based scoring when the LLM output is invalid or fails.

- **Social and profile features**: PRs #33–#38
  - Add run history in My Page.
  - Add running groups, chat, and pace ranking.
  - Add an anonymous community board.
  - Add editable profile editing.
  - Improve the route input sheet.
  - Fix Google sign-in and extend API timeouts.

## 2. Prompt history from the actual iteration-3-demo PRs

### SoonYoung Park 

- PR #29, “Add run tracking navigation”
  - “Keep run tracking in the Android app and use Android location updates during a run.”
  - “Match the runner's location to the route that was already generated.”
  - “Show simple visual turn prompts based on bends in the route.”
  - “Show an off-route message without recalculating a new route.”

### Yewon

- PR #30, “Add a Community tab and share routes after a run”
  - "1. I want to build a route review feature (star rating, comment). 2. I also want to build route sharing and explore (run shared route). I'll do each one on a separate branch, but together they will be a community feature. Right now the bottom bar only has Route and My Page, but I want to add Community there too. When you press the Community button, there should be two tabs at the top: one is a route sharing tab, and the other is a running crew (or group) tab. The route sharing tab is where feature 2 goes. Of course, when routes are shared, I also want people to see the star ratings and reviews (feature 1) for each route together, a bit like a food delivery app."
  - "After I add GPS tracking, someone who has run a route once can leave a review. Same for sharing."
  - "Run shared route shows the route on the map and starts the GPS tracking we will add. Save shared route only saves it as my route. Don't do saving and opening the map together."
  - "PR #29 has been merged too. Redo the work with that."

- PR #31, “Add star ratings and reviews to shared routes”
  - "Sharing first, then reviews."
  - "After I add GPS tracking, someone who has run a route once can leave a review."
  - "only people who saved or ran the route."
  - "Yes, go ahead."
  - "Commit, and write the AI prompts in the PR in more detail."

- PR #32, “Map running preferences to route scoring weights”
  - "Do the 'LLM preference mapping (NL to scoring weights)' task. Last time we went ahead with the scoring weights fixed. This time I want the weights to change depending on the user's natural-language preference. The natural-language input should not be required, though. It should be possible but optional. Also give the user numbered choices like 1, 2, 3... so they can state their preferences as a multiple-choice question where several answers can be selected."
  - "Commit it and open a PR too. Write the AI prompts in the PR in more detail."

- PR #33, “Add a run history tab to My Page”
  - "Add run history to My Page as well. Work on a new branch. Make two tabs on My Page: one for saved routes and one for run history."
  - "Yes, go ahead." (approving the commit and the PR)

- PR #34, “Add running groups with chat and a pace ranking”
  - "I'm going to do running groups now, on a new branch. Recruit 0/n people who will run the same route together. Also build a feature to create a group, and once it reaches the member limit that group is closed. When creating a group, let the host set until when people can join. Make it possible to cancel your participation too. Also make an actual 'run' button, and build a ranking from the records (pace, etc.) of the people who actually ran, based on the GPS tracking records. Add a button so that groups that are about to close (whether by headcount or by time) can be viewed separately, and let people filter to see groups running in a similar neighborhood. Also build a chat feature inside each group."
  - "Yes, go ahead." (approving the commit and the PR)

- PR #35, “Add an anonymous community board”
  - "Also, make one more new tab in Community where people can just post things like their worries. Like the Everytime app. Build like, scrap and comment features too, let people edit and delete posts they wrote themselves, and let people report posts written by others."
  - "I don't understand what you mean."
  - "Hide automatically after 5 reports (recommended)"
  - "Why aren't you building this?"
  - "Yes, go ahead." (approving the commits and the PRs)

- PR #36, “Add an editable profile section to My Page”
  - "On a new branch, remove the name part in the top left of My Page, and make a completely separate section at the top of My Page so that I can edit my profile. Put the profile photo on the left side of the section (and make it possible to upload a photo), and make it possible to set a name and a status message too."
  - "Before going ahead, launch the emulator once."
  - "Put them up as separate PRs, each one."

- PR #37, “Start the route input sheet collapsed”
  - "When I first open the app, the 'Where do you want to run' sheet is open on the Route tab. Make it small at the bottom. Right now it's expanded all the way to the top. Make it start in the pulled-down state."
  - "Put them up as separate PRs, each one."

- PR #38, “Fix Google sign-in on other machines and extend API timeouts”
  - "Where does google_web_client_id go in the code?"
  - "It's not calling, the request to api/v1/auth/google is not happening. The request is not appearing in the backend. Also, for the generate_route API call, please make the API response wait time more than 15 seconds. Sometimes it takes long, but the app waits only 5-10 seconds and drops the connection." Then: "They said this. Fix it. Especially login!! Fix it carefully."
  - "Yes, do it that way."

## 3. What AI did well

- It helped turn implementation ideas into working app features quickly.
- It was effective for product-specific tasks such as route review logic, route preference mapping, and shared-route API design.
- It reduced the time to prototype and test social, profile, and route-guidance features in the app.
- It was used mainly as a coding and design assistant, not as a replacement for human product decisions.
