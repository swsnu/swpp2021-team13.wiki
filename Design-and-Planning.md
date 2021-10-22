# Probloom

## Design and Planning

| Version number | YYYY-MM-DD-DAY | Comment |
|---|---|---|
| 0.1 | 2021-10-23-SAT | Writing design and planning (system architecture, design details, implementation plan, testing plan) |

### Team Information

| Name            | Student ID | Github ID    |
|-----------------|------------|--------------|
| Jeonhyeong Lee  | 2014-16200 | `Zagoshipda` |
| Sangwon Beak    | 2016-12632 | `TLB-MISS`   |
| Myeongseop Jeon | 2017-11655 | `clarkindy`  |
| Jonghyon Kim    | 2019-14461 | `mman39`     |

### System Architecture
#### Overview

#### View

#### Model

#### Controller

### Design Details
#### Frontend Design
##### Component
|Component name|Method name|Parameters|Function|
|---|---|---|---|
|Welcom|
|Sign up|
|Profile|
|Problem set search|
|Problem set create|
|Problem set detail|
|Problem set solve|
|Problem set edit|
|Problem set explanation list|
|Problem set write explanation|
|Decorate|
|Storage|
|Store|
|Topbar|


##### Relation

#### Backend Design
##### API
|Model|API|Get|Post|Put|Delete|
|---|---|---|---|---|---|
|User|
|Problem|
|Comment|
|Explanation|

### Implementation Plan
#### Task Dependency

#### Task Assignment
|Feature|Page|Feature name|Sprint|Difficulty|Days for task|Assigned person|
|---|---|---|---|---|---|---|
| 1-1 | Welcome | Sign in | 2 | low | 2 | Sangwon Beak |
| 2-1 | Sign up | Sign up | 2 | low | 2 | Sangwon Beak |
| 3-1 | Profile | View user profile | 2 | low | 2 | Myeongseop Jeon |
| 3-2 | Profile | Edit user profile | 2 | low | 2 | Myeongseop Jeon |
| 3-3 | Profile | Statistic | 2 | low | 2 | Jeonhyeong Lee |
| 4-1 | Problem set search | Search problem sets | 3 | high | 5 | |
| 5-1 | Problem set create | Make problem set | 3 | mid | 4 | |
| 6-1 | Problem set detail | View each problem set | 3 | low | 4 | |
| 6-2 | Problem set detail | Manipulate comments | 3 | mid | 4 | |
| 7-1 | Problem set solve | Solve problem | 3 | high | 5 | |
| 8-1 | Problem set edit | Edit problem sets | 3 | mid | 4 | |
| 9-1 | Problem set explanation list | Show explanation list | 4 | mid | 4 | |
| 9-2 | Problem set explanation list | Recommend explanation | 4 | low | 3 | |
| 10-1 | Problem set write explanation | Write explanation | 4 | mid | 4 | |
| 11-1 | Decorate | Go to decorate page | 5 | low | 3 | |
| 12-1 | Storage | Store items in storage | 5 | mid | 4 | |
| 13-1 | Store | Buy items in store | 5 | mid | 4 | |

### Testing Plan
Basically, target is 100% coverage. At least 90% coverage must be achieved.

#### Unit Test
Frontend : jest, enzyme
Backend  : django.test

#### Functional Test
Frontend : jest, enzyme
Backend  : django.test

#### Integration Test