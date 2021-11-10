# Probloom

## Design and Planning

| Version number | YYYY-MM-DD-DAY | Comment |
|---|---|---|
| 1.0 | 2021-10-30-SAT | Design and planning (system architecture, design details, implementation plan, testing plan)|

### Team Information

| Name            | Student ID | Github ID    |
|-----------------|------------|--------------|
| Jeonhyeong Lee  | 2014-16200 | `Zagoshipda` |
| Sangwon Beak    | 2016-12632 | `TLB-MISS`   |
| Myeongseop Jeon | 2017-11655 | `clarkindy`  |
| Jonghyon Kim    | 2019-14461 | `mman39`     |

### System Architecture
#### Overview
![Overview](https://user-images.githubusercontent.com/84663712/139382541-f8484a49-81d2-42fb-bf32-d49df37d3904.PNG)

#### View
Clients interact with views by http request/response.
##### Container
![container](https://user-images.githubusercontent.com/84663712/138792305-ee174969-9cdf-4cf9-9e18-b42ee3c11a50.png)

##### Component
![component](https://user-images.githubusercontent.com/84663712/138552160-a40c773b-7302-48ae-a4b7-4291c02961a6.png)

|Page name|Path|Function|
|---|---|---|
|Welcome|/login|Sign in|
|Sign up|/signup|Sign up|
|Profile|/user/:id/summary|Write and see user's profile.|
| |/user/:id/statistics|Check user statistics.|
|Problem set search|/problem/search|Search problem set by specific criteria.|
|Problem set create|/problem/create|Create new problem set.|
|Problem set detail|/problem/:id/detail|Check details of problem set.|
| | |Check comments of problem set and create/modify own comments.|
|Problem set solve|/problem/:id/solve|Solve problem set|
|Problem set edit|/problem/:id/edit|Edit problem set|
|Problem set explanation list|/problem/:id/explanation|See explanations for problem set.|
| | |Recommend nice explanations.|
|Problem set write explanation|/problem/:id/explanation/create|Create new explanation.|
|Decorate|/user/:id/decorate|See appearance of user's city.|
|Inventory|/user/:id/inventory|Check items in user's inventory.|
|Shop|/shop|Buy new items.|

#### Model(ER Diagram)
![Model](https://user-images.githubusercontent.com/84663712/139517377-ae1f8967-1ba6-4918-962a-d27026fd4e30.PNG)
PK and FK mean primary key and foreign key. Lines connected to attributes mean related name in Django model. Otherwise, it means related name is unnecessary because it won't be used. At the end of lines, two vertical lines means cardinality 1..1 and crow feat means 0..*.

#### Controller
All data is carried by .json.

|View|Model|API|data|direction(to)|
|---|---|---|---|---|
|Welcome|User|/api/user/:id|User object|->|
| |User|/api/user|list(User object)|<-|
|Sign up|User|/api/user|User object|->|
| |User|/api/user|list(User object)|<-|
|Profile|UserProfile|/api/user/:id/profile|UserProfile object|<-|
| | |/api/user/:id/profile|UserProfie object|->|
| |UserStatistics|/api/user/:id/statistics|UserStatistics object|<-|
|Problem set search|Problem|/api/problem|list(Problem object)|<-|
| |Solved|/api/solved/:p_id|list(Solved object)|<-|
|Problem set create|Problem|/api/problem|title, type, tag, difficulty, content, solution, creator|->|
|Problem set detail|Problem|/api/problem/:id|Problem object|<-|
| |Solved|/api/solved/:u_id/:p_id|result|<-|
| |Comment|/api/comment/:p_id|list(Comment object)|<-|
| | |/api/comment|id, content|->|
|Problem set solve|Solved|/api/solved|Solved object|->|
|Problem set edit|Problem|/api/problem/:id|title, type, tag, difficulty, content, solution|->|
|Problem set explanation list|Explanation|/api/explanation/:p_id|list(Explanation object)|<-|
|Problem set write explanation|Explanation|/api/explanation|content, creator|->|
|Decorate|UserInventory|/api/user/:id/inventory/coins|coins|<-|
| | |/api/user/:id/inventory/decoration|list(Decoration object)|<-|
|Inventory|UserInventory|/api/user/:id/inventory/coins|coins|<-|
| | |/api/user/:id/inventory/decoration|list(Decoration object)|<-|
|Shop|Decoration|/api/decoration|list(Decoration object)|<-|
| |UserInventory|/api/user/:id/inventory/coins|coins|->|
| | |/api/user/:id/inventory/decoration|Decoration object|->|

### Design Details
#### Frontend Design
![Frontend](https://user-images.githubusercontent.com/84663712/139520258-a354cb57-3652-4f36-a161-3363e4ec3f1d.png)

|Container name|Method name|Parameters|Function|
|---|---|---|---|
|Welcome|onClickSignUpButton| |Redirect to sign up page.|
| |onClickSignInButton| |Find matched user to written login info. Redirect to problem set search page if it is successful. Otherwise, request is denied and an alert pops up.|
|SignUp|onClickSignInButton| |Redirect to welcome page.|
| |onClickSignUpButton| |Check email/username, password is valid and password is same as password confirmation. Sign Up is confirmed if all test are passed. Redirect to welcome page. Otherwise, request is denied and an alert pops up.|
|TopBar|onClickLogOutButton| |Log out user and redirect to sign in page.|
| |onClickProfileButton| |Redirect to profile page.|
|Profile|onClickSearch| |Redirect to problem set search page.|
| |onClickDecorate| |Redirect to decorate page.|
|ProfileSummary|onClickModifyIntroductionButton| |Change state to 'editing : true', which show text area to edit introduction.|
| |onClickCancelIntroductionButton| |Ask the user want to cancel editing though changes will be lost. If confirmed, just change state to 'editting : false'.|
| |onClickConfirmIntroductionButton| |Change introduction to the content in text area unless it is empty. Change state to 'editing : false'.|
|Problem set search|onClickSearchButton| |Searche problem sets that match each filter and search term you set.|
| |onClickDetailTab| |Provides a filter that applies the search term entered by the user to the title or content, and a filter that applies to open or own.|
| |onClickTagButton| |Provides a filter that applies the search term entered by the user by tag.|
| |onClickSortTab| |Provides a method for sorting the searched problem set.|
| |onClickMakeProblemButton| |Redirect to the create problem page.|
| |onClickTitle| |Redirect to the detail page of the clicked problem set title.|
|Problem set create|onClickBackButton| |Cancel creating and redirect to problem set search page.|
| |onClickConfirmButton| |Create a new problem.|
|Problem set detail|onClickBackButton| |Redirect to problem set search page.|
| |onClickSolveProblemButton| |Redirect to problem set solve page.|
| |onClickEditProblemButton| |Redirect to problem edit page.|
| |onClickExplanationButton| |Redirect to problem set explanation page.|
| |onClickDeleteProblemButton| |Delete own problem set.|
| |onClickCommentButton| |Post a new comment.|
| |onClickEditCommentButton| |Edit own comments.|
| |onClickDeleteCommentButton| |Delete own comments.|
|Problem set solve|onClickBackButton| |Redirect to problem set detail page.|
| |onClickChoiceButton|index:Number|Update selected choice to index|
| |onClickSubmitButton| |Check the answer and tell result by alert. Change user status according to the result. Redirect to problem set detail page.|
|Problem set edit|onClickBackButton| |Cancel editting and redirect to problem set detail page.|
| |onClickConfirmButton| |Edit problem set made by user.|
|Problem set explanation list|onClickBackButton| |Redirect to problem set detail page.|
| |onClickWriteExplanationButton| |Redirect to problem set write explanation page.|
| |onClickSortMethodButton| |Show new buttons with keys for sorting.|
| |onClickLatestButton| |Sort explanation list by latest and show it.|
| |onClickMostRecommendationButton| |Sort explanation list by most recommendation and show it.|
| |onClickRecommendButton| |Toggle recommend state of user status. Increase or decrease recommend count of problem status according to recomend state of user status.|
|Problem set write explanation|onClickBackButton| |Ask if the user leave the page though changes will not be saved. If confirmed, redirect to explanation list page. Otherwise, nothing changes.|
| |onClickSubmitButton| |Check content. If it is not empty, create new explanation and add it to explanation list. Redirect to problem set explanation list page. Otherwise, request is denied and an alert pops up.|
|Decorate|onClickBackButton| |Redirect to profile page.|
| |onClickInventoryButton| |Redirect to inventory page.|
|Inventory|onClickBackButton| |Redirect to decorate page.|
| |onClickShopButton| |Redirect to shop page.|
| |onClickPageButton|page:Number|Show entries in selected page #.|
| |onClickCategoryButton| |Show new buttons with categories.|
| |onClickAllButton| |Remove filter for category.|
| |onClickSelectCategoryButton|category:string|Set filter for category. Show entries passed filter exclusively.|
| |onClickSortMethodButton| |Show new buttons with keys for sorting.|
| |onClickLatestButton| |Sort explanation list by latest and show it.|
| |onClickAlphabeticalButton| |Sort explanation list alphabetically.|
|Shop|onClickBackButotn| |Redirect to inventory page.|
| |onClickBuyButton|id:Number|Check the amount of coins user has. If it is sufficient, decrease it by price of the selected one, and add it to the user's inventory. Redirect to inventory page. Otherwise, request is denied and an alert pops up.|
| |onClickPageButton|page:Number|Show entries in selected page #.|
| |onClickSortMethodButton| |Show new buttons with keys for sorting.|
| |onClickLatestButton| |Sort explanation list by latest and show it.|
| |onClickAlphabeticalButton| |Sort explanation list alphabetically.|

##### Relation
![Relation](https://user-images.githubusercontent.com/84663712/139520260-5a5c5ca7-d610-44c3-b3d7-b38a999a730d.PNG)

#### Backend Design
##### API
|Model|API|Get|Post|Put|Delete|
|---|---|---|---|---|---|
|User|/api/user|Get list of all users|Create a new user| | |
| |/api/user/:id|Get details of specific user| |Toggle login status| |
|UserProfile|/api/user/:id/profile|Get profile of specific user| |Edit introduction of the user| |
|UserStatistics|/api/user/:id/statistics|Get statistics of specific user| | |
|UserInventory|/api/user/:id/inventory/coin|Get the number of coins the user has| |Change the number of coins the user has| |
| |/api/user/:id/inventory/decoration|Get list of all decorations the user has|Add a new decoration| | |
|Problem|/api/problem|Get list of all problems|Create a new problem| | |
| |/api/problem/:id|Get details of specific problem| |Edit info of the problem|Delete the problem|
| |/api/problem/:id/recommend|Get list of all recommenders|Add a new recommender| |Cancel recommendation|
|Solved|/api/solved| |Add new try with result| | |
| |/api/solved/:p_id|Get result of specific problem| | | |
| |/api/solved/:u_id/:p_id|Get result of specific user for specific problem| |Set the result to 'correct'| |
|Comment|/api/comment|Get list of all comments|Create new comment| | |
| |/api/comment/:id|Get details of specific comment| |Edit content of the comment|Delete the comment|
|Explanation|/api/explanation|Get list of all explanation|Create new explanation| | |
| |/api/explanation/:id|Get details of selected explanation| |Edit the explanation|Delete the explanation|
| |/api/explanation/:id/recommend|Get list of all recommenders|Add a new recommender| |Cancel recommendation|
|Decoration|/apix/decorate|Get list of all decorations| | | |
| |/api/decoration/:id|Get details of selected decoration| | | |

### Implementation Plan
#### Task Dependency
![Task Dependency](https://user-images.githubusercontent.com/84663712/138545963-14986499-8c8c-40e0-9495-904c81dbed83.png)

#### Task Assignment
|Feature|Page|Feature name|Sprint|Difficulty|Days for task|Assigned person|
|---|---|---|---|---|---|---|
| 1-1 | Welcome | Sign in | 2 | low | 2 | Sangwon Beak |
| 2-1 | Sign up | Sign up | 2 | low | 2 | Sangwon Beak |
| 3-1 | Profile | View user profile summary | 2 | low | 2 | Myeongseop Jeon |
| 3-2 | Profile | Edit user profile summary | 2 | low | 2 | Myeongseop Jeon |
| 3-3 | Profile | View user profile statistic | 2 | low | 2 | Jeonhyeong Lee |
| - | - | Top bar | 3 | low | 2 | Jonghyon Kim |
| 4-1 | Problem set search | Search problem sets | 3 | high | 5 | Jonghyon Kim |
| 5-1 | Problem set create | Make problem set | 3 | mid | 4 | Sangwon Beak |
| 6-1 | Problem set detail | View each problem set | 3 | low | 4 | Sangwon Beak |
| 6-2 | Problem set detail | Modify comments | 3 | mid | 4 | Sangwon Beak |
| 7-1 | Problem set solve | Solve problem | 3 | high | 5 | Myeongseop Jeon |
| 8-1 | Problem set edit | Edit problem sets | 3 | mid | 4 | Myeongseop Jeon |
| 9-1 | Problem set explanation list | Show explanation list | 4 | mid | 4 | Jeonhyeong Lee |
| 9-2 | Problem set explanation list | Recommend explanation | 4 | low | 3 | Jeonhyeong Lee |
| 10-1 | Problem set write explanation | Write explanation | 4 | mid | 4 | Jeonhyeong Lee |
| 11-1 | Decorate | Go to decorate page | 5 | low | 3 | Jonghyon Kim |
| 12-1 | Inventory | Store items in inventory | 5 | mid | 4 | Jonghyon Kim |
| 13-1 | Shop | Buy items in shop | 5 | mid | 4 | Sangwon Beak |

#### Risk
Because there are pages associated with problem set in sprint 3, it will be harsh schedule to implement all of them. Therefore contents in sprint 5 which is decorating city part may shrink and be replaced to buffer for previous sprints.

### Testing Plan
Writing codes and testing will be taken in same sprint. Basically, target is 100% coverage. At least 90% coverage must be achieved. If it is not achieved, increasing test cases gradually sprint to sprint is needed.

#### Unit Test
- Frontend : `jest`, `enzyme`
- Backend  : `django.test`

#### Functional Test
- Frontend : `jest`, `enzyme`, `testing-library`
- Backend  : `django.test`

#### Acceptance & Integration test
Manual testing (Cucumber is planned)