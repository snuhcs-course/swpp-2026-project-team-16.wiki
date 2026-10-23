# Iteration 2 – Prompt Log

Selected prompts from the [AI Collaboration Report – Iteration 2](AI-Collaboration-Report-–-Iteration-2), grouped by PR. This is not a complete list of prompts. Yewon’s prompts are copied as they appeared in the Claude Code session, with English translations in brackets. SoonYoung’s and Anton’s prompts are taken from the AI notes in their PRs.

## Yewon Lee (Claude Code)

**PR #10 – Account management UI**

- “account management UI를 추가하고 싶어. 로그인/회원가입/로그아웃 기능 구글 로그인도 추가할 거야. backend는 건들지 말고 오직 frontend만 건드려줘”  
  [Add an account management UI with log-in, sign-up, log-out, and Google sign-in. Don’t touch the backend; make changes only to the frontend.]
- “이상한 부분 없어?”  
  [Is anything odd?]
- “1, 2 수정해주고 3. username으로 통일 4. log-in으로 통일”  
  [Fix items 1 and 2. For item 3, use “username” consistently. For item 4, use “log-in” consistently.]

**PR #12 / #13 – Resolving a conflict in a teammate’s PR**

- “이거 내 PR 아닌데 conflict 있어서 그냥 내가 conflict 해결해주고 빨리 merge하고 싶은데”  
  [This isn’t my PR, but it has a conflict. I want to resolve it myself so we can merge it quickly.]

**PR #15 – Frontend-backend integration**

- “다 됐고 내 이메일 계정도 자동으로 잘 뜨는데 cannot reach the server라고 떠. 그리고 escaperoom은 꺼줘 아예”  
  [Everything is done, and my email account shows up as expected, but it says “cannot reach the server.” Also, shut down escaperoom completely.]
- “로그인됐어. 그런데 my page에 들어가면 request failed(500)이라고 떠”  
  [I’m logged in, but when I open My Page, it says “request failed (500).”]
- “지금 떠 있는 2026-10-07에 생성된 10.03km route가 내 계정에 뜨는데 잘 된 거 맞아? 어떤 계정으로 로그인해도 저거 뜨는 거 아니지?”  
  [A 10.03 km route created on 2026-10-07 is showing in my account. Is that expected? It doesn’t show up for every account, does it?]
- “integration 측면에서 더 할 거 없어?”  
  [Is there anything else to do for the integration?]

**PR #14 – Route naming**

- “이름 입력 안 할 거야. 그냥 기본값 쓰게 하고 나중에 이름 수정할 수 있게 하고 싶어”  
  [I don’t want to ask users to enter a name. Use a default name and let them change it later.]

**PR #16 – Scoring and data-based briefings**

- “아직 고도 데이터 없어? PR에 있지 않았어?”  
  [Is elevation data still unavailable? Wasn’t it included in a PR?]
- “가장 좋은(좋은의 기준은 모르겠지만 거리는 확실히 아님, 물론 거리가 될 수도 있겠지만, 사용자가 뛰는 거의 편의가 될 수도 있고 큰길 중심일 수도 있고) 후보 3개 보여주고 싶어 가로로 box 세 개로”  
  [I want to show the three best candidates in boxes side by side. I’m not sure how to define “best,” but it shouldn’t be based on distance alone. It could also reflect how convenient the route is to run or whether it follows main roads.]
- “근데 우리 웹 서비스는 안 하는데? 안드로이드만 하면 돼”  
  [But we’re not building a web service. We only need to support Android.]
- “왜 overpass가 새 지역 요청을 거부하고 있는지 확인해”  
  [Check why Overpass is refusing requests for new areas.]

**PR #17 – Local street graph**

- “route 이제 잘 만들어져? 확인했어? 확인하면 커밋해”  
  [Are routes being generated properly now? Did you check? Commit once you’ve verified it.]

**PR #18 – Swipe-to-delete**

- “생성된 route list에서 각 route를 왼쪽으로 슬라이드하면 삭제 버튼이 같은 높이로 나오고, 많이 슬라이드하면 아예 삭제되는 기능 만들고 싶어. 새로운 브랜치로 작업”  
  [In the generated route list, swiping a route left should reveal a delete button at the same height. Swiping it farther should delete the route. Work on a new branch.]

**Not merged – Place search latency (investigated, then dropped)**

- “장소 검색(자동완성) 왜 이렇게 오래 걸려 로딩이?”  
  [Why does place search (autocomplete) take so long to load?]
- “바로 TMAP에서 영어 결과를 가져올 수는 없어?”  
  [Can’t we get English results directly from TMAP?]

## SoonYoung Park (ChatGPT 6 Luna; translated by the author in the PR)

**PR #12 – Traffic signal counting**

- “I want the route result to show how many traffic-light crossings there are. I think we may need to inspect the generated route and its directions. How should I approach this?”
- “I think ‘counting traffic lights’ is better. I mean the number of traffic lights I actually encounter while running.”

**PR #19 – Slope colors**

- “I want to color the generated route using the slope calculated for each segment. Please help me update the Android map without changing the route-generation algorithm.”
- “Please check my `RouteMap.kt`, `RouteViewModel.kt`, and `RouteResultScreen.kt`, and show me how to pass the slope segments to both the regular map and the full-screen map.”

## Anton (ChatGPT 6 Luna)

**PR #11 – Saved-route name API**

- “I added name field to M2M UserSavedRoute model. Make me crud operation views so user can save route by name and change it.”
- “Check my current code for bugs and tell me the way to fix them”

**PR #23 – Authentication API tests**

- “How do I run these Django tests?”
- “What should I test for these Django authentication functions?”

**PR #24 – Saved-route API tests**

- “What behaviors should I test for these saved route views?”
- “How can I test authenticated Django REST Framework views and their responses?”
- “How should I test saving a temporary route, renaming a saved route, and deleting it?”