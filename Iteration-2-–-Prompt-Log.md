# Iteration 2 – Prompt Log

Input prompts for [AI Collaboration Report – Iteration 2](AI-Collaboration-Report-–-Iteration-2), grouped by PR. Yewon's prompts are quoted verbatim from the Claude Code session (Korean, with an English translation in brackets). SoonYoung's and Anton's prompts are copied from the AI notes in their PRs. Short replies such as "커밋해줘" [commit it] and prompts about writing reports are left out.

## Yewon Lee (Claude Code)

**PR #10 – account management UI**
- "account management UI를 추가하고 싶어. 로그인/회원가입/로그아웃 기능 구글 로그인도 추가할 거야. backend는 건들지 말고 오직 frontend만 건드려줘" [Add account UI: log-in/sign-up/log-out, and Google log-in later. Don't touch the backend, frontend only.]
- "이상한 부분 없어?" [Is there anything odd?]
- "1, 2 수정해주고 3. username으로 통일 4. log-in으로 통일" [Fix 1 and 2, use "username" consistently, use "log-in" consistently.]
- "이 PR에 대해서 … 라고 의견이 왔어. 그리고 iter2-demo와 머지가 지금 안돼 conflict가 있어. 이거도 해결해줘" [We got this review comment on the PR. Also it can't merge into iter2-demo because of a conflict; resolve that too.]

**PR #12 / #13 – conflict on a teammate's PR**
- "이거 내 PR 아닌데 conflict 있어서 그냥 내가 conflict 해결해주고 빨리 merge하고 싶은데" [This isn't my PR, but it has a conflict; I want to resolve it myself and merge quickly.]

**PR #15 – front-back integration**
- "account management front-back integration을 해야 해. 새로운 브랜치 파서 진행해줘" [We need account management front-back integration. Create a new branch and do it.]
- "다 됐고 내 이메일 계정도 자동으로 잘 뜨는데 cannot reach the server라고 떠. 그리고 escaperoom은 꺼줘 아예" [Everything works and my email account shows up, but it says cannot reach the server. And shut down escaperoom completely.]
- "로그인됐어. 그런데 my page에 들어가면 request failed(500)이라고 떠" [Log-in worked, but My Page says request failed (500).]
- "지금 떠 있는 2026-10-07에 생성된 10.03km route가 내 계정에 뜨는데 잘 된 거 맞아? 어떤 계정으로 로그인해도 저거 뜨는 거 아니지?" [The 10.03km route from 2026-10-07 shows on my account. Is that right? It doesn't show for every account, does it?]
- "integration 측면에서 더 할 거 없어?" [Anything else to do for integration?]
- "다 해줘 1, 2, 3, 4. 회원가입 입력값 검증도 같이 해줘. test_route_names는 뭐야?" [Do all of 1-4, add sign-up input validation too. What is test_route_names?]

**PR #14 – route name**
- "이름 입력 안 할 거야. 그냥 기본값 쓰게 하고 나중에 이름 수정할 수 있게 하고 싶어" [I won't ask for a name. Use a default and let users rename later.]

**PR #16 – scoring and data-based briefing**
- "아직 고도 데이터 없어? PR에 있지 않았어?" [Is there no elevation data yet? Wasn't it in a PR?]
- "가장 좋은(좋은의 기준은 모르겠지만 거리는 확실히 아님, 물론 거리가 될 수도 있겠지만, 사용자가 뛰는 거의 편의가 될 수도 있고 큰길 중심일 수도 있고) 후보 3개 보여주고 싶어 가로로 box 세 개로" [I want to show the best 3 candidates (not sure what "best" is; not just distance, maybe running convenience or main roads) as three boxes side by side.]
- "근데 우리 웹 서비스는 안 하는데? 안드로이드만 하면 돼" [But we don't do a web service. Android only.]
- "왜 overpass가 새 지역 요청을 거부하고 있는지 확인해" [Check why Overpass is refusing requests for new areas.]

**PR #17 – local street graph**
- "route 이제 잘 만들어져? 확인했어? 확인하면 커밋해" [Are routes generated properly now? Did you check? Commit once you've checked.]

**PR #18 – swipe-to-delete**
- "생성된 route list에서 각 route를 왼쪽으로 슬라이드하면 삭제 버튼이 같은 높이로 나오고, 많이 슬라이드하면 아예 삭제되는 기능 만들고 싶어. 새로운 브랜치로 작업" [In the route list, sliding a route left shows a delete button of the same height, and sliding far deletes it. Work in a new branch.]

**Not merged – place search latency (investigated, then dropped)**
- "장소 검색(자동완성) 왜 이렇게 오래 걸려 로딩이?" [Why does place search (autocomplete) take so long to load?]
- "바로 TMAP에서 영어 결과를 가져올 수는 없어?" [Can't we get English results directly from TMAP?]

**PR #21 – unit tests**
- "나도 내가 한 부분에 대해서 unit test 작성하고 PR 올려줘" [Write unit tests for my parts and open a PR.]

## SoonYoung Park (ChatGPT 6 Luna; translated by the author in the PR)
**PR #12 – traffic signal counting**
- "I want the route result to show how many traffic-light crossings there are. I think we may need to inspect the generated route and its directions. How should I approach this?"
- "I think "counting traffic lights" is better. I mean the number of traffic lights I actually encounter while running."

**PR #19 – slope colors**
- "I want to color the generated route using the slope calculated for each segment. Please help me update the Android map without changing the route-generation algorithm."
- "Please check my `RouteMap.kt`, `RouteViewModel.kt`, and `RouteResultScreen.kt`, and show me how to pass the slope segments to both the regular map and the full-screen map."

## Anton (ChatGPT 6 Luna)
**PR #11 – saved route name API**
- "I added name field to M2M UserSavedRoute model. Make me crud operation views so user can save route by name and change it."
- "Check my current code for bugs and tell me the way to fix them"
