# ProbLoom

## Requirements and Specification Document

### Document Revision History
|Version number|YYYY-MM-DD-DAY|Comment|
|---|---|---|
|1.0|2021-10-16-SAT|Initial version with project requirements and specification (user stories, user interface requirements)|

### Team Information
|Name|Student_ID|Github_ID|
|---|---|---|
|JeonHyeong Lee|2014-16200|Zagoshipda|
|SangWon Beak|2016-12632|TLB-MISS|
|MyeongSeop Jeon|2017-11655|clarkindy|
|JongHyon Kim|2019-14461|mman39|

<br/>
<br/>
<br/>

## Abstract

Studying is very important in life, but a lot of people also think it is such a burden. Here, ProbLoom can help you. ProbLoom is an educational web service that helps self-directed learning. Don’t be bored, have fun. Create your own problem sets for various fields of study and add your solution. When you finish studying, you can solve your own problem sets to check the level of understanding. You can also share your problem set with others. Tag your problem with suitable fields such as history, language, mathematics, science, and so on. If you 'open' the problem set, other people can solve your problem set. Of course, you can also solve other people's 'open' problem sets, too. You can make comments to each problem set and this will help you discuss with others. Enjoy and motivate yourself with our unique rewarding system. You will get some points by solving problems correctly. You can get unique badges according to your achievements and you can check them on your profile. You can also decorate your profile with various items in our item store. Through ProbLoom, you will be able to actively study like playing a game.

<br/>
<br/>
<br/>

## Customer

Learning is generally considered as an activity which involves consistent and tedious effort. On many occasions, people ambitiously decide to learn something they want, only to find themselves giving up with various reasons. ProbLoom can be used by all people who want to learn new subjects by making and solving problems. However, we specifically target people who are also trying other studying methods, with little or no effect.


## Competitive Landscape

There are several services in the market where people can share and solve problems. However, they mostly focus on solving existing problems. In this section, we provide examples of such services. Then we show how ProbLoom is intended to be different from those services.

### *QANDA*

[*QANDA*](https://qanda.ai) is a learning platform where students can share problems and receive their solutions and explanations from tutors. A student can submit a problem, which is compared with existing problems in the database. The student can find the answer if the solution is available in the database. Students can also ask questions if they are unsatisfied with the answers or need more explanations. Tutors can answer the questions to get monetary rewards. In *QANDA*, those who submit problems and solve problems are strictly divided; one cannot both make and solve problems. Also, their services are primarily focused on pre-calculus mathematics problems.

### *Chegg*

[*Chegg*](https://www.chegg.com) originally started as a textbook rental platform, but it is now more known with their knowledge base of solutions to college textbook problems. With a monthly fee, students can subscribe to their service which gives access to their database of textbook solutions. Subscribers can also submit questions which are answered by fellow users. Their services primarily focus on problems from college textbooks and assignments.

### *Stackoverflow*

[*Stackoverflow*](https://stackoverflow.com/) is one of the largest public platforms that people can question & answer about computer programming. It is a community-based space to find and contribute answers to technical questions. Users can get some badges and reputation based on their activities.

### Our Focus

We believe that one can learn via making problems as well as solving problems. By making problems and explaining their solutions, one can learn what cannot be learned from merely solving problems. Unlike the competitors mentioned above, where problems are brought from outside sources, we encourage the users to make their own problems.

We also believe that the reason why learning is so tedious is partly because there is not enough immediate reward for the learner's effort. We provide rewards to their effort with elements of games. Unlike the competitors, which mainly focus on rewarding solvers, we try to reward learners.

<br/>
<br/>
<br/>

## Project overview
|Page #|Page name|
|--|---|
|1 | Welcome page|
|2 | Sign up page|
|3 | Profile page|
|4 | Problem set search page|
|5 | Problem set create page|
|6 | Problem set detail page|
|7 | Problem set solve page|
|8 | Problem set edit page|
|9 | Problem set explanation list page|
|10 | Problem set write explanation page|
|11 | Decorate page|
|12 | Storage page|
|13 | Store page|

![storyboard_summary](https://user-images.githubusercontent.com/34166218/137546772-992e8269-17a8-4434-a530-2d82289671d0.PNG)

<br/>
<br/>
<br/>

## User Stories

#### ___user stories for the previous sprints and those for the current sprint___

<br/>

## 1. Welcome page

#### Feature
F1-1. Sign in

#### Actors
Users first come in to ProbLoom.

#### Scenario
1. When user first come in, [1. Welcome page] shows up. 
2. There are sign up button and sign in button.
2. User can sign in or sign up
3. User can type in username or email, and password.

#### Acceptance tests
1. Sign in when user clicked sign in button if email and password matches with user database.
2. If sign in, go to [4. Problem set search page].
3. If not, stay in the page and notify the incorrect error.

<br/>

## 2. Sign up page

#### Feature
F2-1. Sign up

#### Actors
Users who want to sign up (create an account) ProbLoom.

#### Scenario
1. When user first come in, [1. Welcome page] shows up. 
2. There are sign up button and sign in button.
2. If clicked sign up button, user go to [2. Sign up page].

#### Acceptance tests
1. Sign up box includes email, password, username, and confirm button.
2. Email rule should be passed.
3. Password rule should be passed.
4. Id rule should be passed.
5. If all done correctly, redirect to [1. Welcome page].
6. If click back button, go back tp [1. Welcome page].

<br/>

## 3. Profile page

#### Feature
F3-1. View user profile

#### Actors
Users who want to get information about themselves

#### Scenario
1. Accessing the profile page
   1. Assume that the user is signed in and in an arbitrary page.
   2. On the navigation bar of the page, the user can find a button whose label contains their username.
   3. When the user clicks the button, a drop-down menu appears, and the user can find 'view profile' button.
   4. When the user clicks the 'view profile' button, the user is directed to their profile page.
2. Viewing the summary of the user profile
   1. The profile page consists of one or more tabs. When the user accesses a profile page, the default tab they see is the summary tab.
   2. On the upper part of the page, user can see their username and email. The user can also find their introduction, which is a text describing the user, if they have written it.
   3. Below the username, email, and introduction, there is a button labeled 'edit introduction', or 'write an introduction' if the user does not have an introduction. When the user clicks it, an input text box appears where the introduction should have been, and two buttons labeled 'save" and "cancel' appears where 'edit introduction' button was. Then, the user can modify the introduction and either save the change or cancel the modification and roll back to previous introduction.

#### Acceptance Tests
1. - Given the user is in 'problem set list page',
   - When the user finds their username in the navigation bar and clicks it,
   - And the user finds 'view profile' button and clicks it,
   - The user should see the text 'summary'.
   - Below 'summary', the user should see their username and email.
2. - Given the user is in summary tab and have written an introduction,
   - The user should see the introduction they have written.
   - Below the introduction, the user should see the button named 'edit introduction'.
   - When the user clicks the button,
   - The user should see a input text box filled with the introduction they have written.
3. - Given the user is in summary tab and have not written an introduction,
   - The user should see a button labeled 'write an introduction'.
   - When the user clicks the button,
   - The user should see an empty input text box.
4. - Given the user is in summary tab and clicked 'edit introduction' or 'write an introduction' button,
   - When the user writes a new introduction,
   - And the user clicks a button labeled 'save',
   - The user should see the text they have written.
5. - Given the user is in summary tab and clicked 'edit introduction' or 'write an introduction' button,
   - When the user writes a new introduction,
   - And the user clicks a button labeled 'cancel',
   - The user should not see the text they have written.
   - If the user was editing the introduction, the user should see the previous introduction.

<br/>

#### ___user stories that you plan to get to in future sprints___

<br/>

## 4. Problem set search page

#### Feature
F4-1. Search problem sets.

#### Actor
Who wants to find new problems.

#### Scenario
1. When user first enters the search page, the titles of each opened problem set are listed in the most recent order. In the top bar of the page, there are search bar, detail tab, search button, tag button, and sort tab.
2. In the search bar, user can search problem sets by title and content. If user clicks the detail tab, use can determine two fields. The first field is the range to which the search term will be applied, which is as follows: ‘title + content’, ‘title’, ‘content’. Default is 'title + content'. The second field is a field that selects 'open' or 'own'. Default is open.
3. If user presses the tag button, a list of detailed tags is displayed. Default is 'All'. Clicking on a tag, lists the tags of the next level (if exists), and allows user to select a tag from that level. The next level tag also defaults to 'All'. If use clicks the selected tag once more, the selected tag is canceled. Multiple tags can be selected.
4. By clicking the sort tab, user can select one of the following ways to sort problem sets: date, solved person, recommend. Default is date.
#### Acceptance Test
  1. If the user presses the search button without entering anything into the search bar, the default page is displayed.
  2. If user enters a search term in the search bar and click the search button, problem sets with title (or content if user selects 'content' in detail tab) containing the search term are listed.
  3. If user selects 'own' in detail tab then presses the search button, user will be searched among the problem sets you have created.
  4. After selecting tags, click the select button below to apply the selected tag. but if user clicks the cancel button below or click the tag button again, the selected tags are not applied.
  5. After clicking select button in tag list, if user enters a search term again and press search button, problem sets to which the tag is applied are listed.
  6. If user selects a sorting method in sort tab then presses the search button, problem sets to which the sorting method is applied are listed.
  7. If user clicks the title of a listed problem, user will be redirected to the detail page of the problem set.

<br/>

## 5. Problem set create page

#### Feature
F5-1. make problem set (problem & solution)

#### Scenario
1. When in [problem set list page], user click the make problem button.
2. Route to make problem page.
3. Make problem page includes 
- A. problem set name
- B. problem set scope
- C. problem set tag 
- D. problem set type
- E. problem statement
- F. solution statement
- G. problem set difficulty
4. Press confirm button to complete.

#### Acceptance tests
1. Rules for A to G should be passed.
2. User can go back to [4. Problem set search page].

<br/>

## 6. Problem set detail page

#### Feature
F6-1. View each problem set

#### Actor
Who wants to view each problem set.

#### Scenario
1. On this page, the problem set's title, content, comments, solve problem button, back button, comment button, and comment input box are displayed. 
2. If the user has created this problem set, the edit prop and delete prop buttons are displayed at the top. However, if it is an open problem set, the delete button is not displayed.
3. If the user who created this problem set or the user who solved this problem set, the explanation button is displayed.4. In each comment field, the nickname and contents of the user who wrote the comment are displayed. If the user on this page is the user who wrote the comment, the edit comment and delete comment buttons are displayed next to the nickname.
#### Acceptance Test
1. When user clicks the solve problem button, user will be redirected to the solve page.
2, When user who created this problem set clicks the edit prop button, user will be redirected to the edit page.
3. When user who created this problem set clicks the delete prop button, a warning message "Are you sure you want to delete this problem set?" pops up. When the OK button is pressed, the problem set is deleted and redirected to the user page.
4. When user who created this problem set or the user who solved this problem set clicks the explanation button, user will be redirected to the explanation page.
5. When the user inputs a comment in the comment input box and presses the comment button, the comment is posted.
6. When user who wrote a specific clicks the delete comment button of it, a warning message "Are you sure you want to delete this comment?" pops up. When the OK button is pressed, the comment is deleted.
7. When user who wrote a specific clicks the edit comment button of it, user can edit it in the comment input box.

<br/>

## 7. Problem set solve page

#### Feature
F7-1. solving problem

#### Actor
who want to try problems

#### Scenario
1. At the problem detail page, clicking 'solve problem' button makes the user move to solve problem page,
2. With content of problem shown, area to answer appears, which depends on the type of the problem. 
   - 2.1 Some options appear if it is a multiple choice problem. Choose answer and click it.
   - 2.2 Input area appears if it is a subjective problem. Write answer in input.
3. Clicked 'submit' button, result will be shown by alert according to whether the answer is right or not. At the same time, user returns to problem detail page.

#### Acceptance Test
1. Clicking 'solve problem' button changes current page to solve problem page
2. If the problem type is multiple choice, multiple buttons appear.
3. If the problem type is subjective, input area appears.
4. Clicking 'submit' button changes current page to problem detail page of proper problem.
5. With right answer, state of the problem for user changes to 'correct'.
6. With wrong answer, state of the problem for user changes to 'fail' if and only if the state was 'unsolved'.

<br/>

#### Feature
F7-2. back to problem detail page

#### Actor
who want to suspend solving problem.

#### Scenario
1. At solve problem page, clicking 'back to problem detail page' button makes the user move to problem detail page.

#### Acceptance Test
1. Clicking 'back to problem detail page' button changes current page to problem detail page.

<br/>

## 8. Problem set edit page

#### Feature
F8-1. Edit problem sets.

#### Actor
Who wants to edit own problem set

#### Scenario
1. What is displayed on this page is almost same as the create page. However, problems that have already been created are displayed as they are.	
2. There is a list of problem numbers at the top of the page.3. There is an edit button at the bottom of the page.

#### Acceptance Test
1. When user select an problem number, the problem with that number is displayed.2. Click the edit button to apply the edit and redirect to the detail page.

<br/>

## 9. Problem set explanation list page

#### Feature
F9-1. show explanation list

#### Actor
who wants more detailed explanation or opinions.

#### Scenario
1. Unless user get 'correct' for the problem, 'explanation list' button do not appear.
2. At problem detail page, clicking 'explanation list' button makes the user move to explanation list page.

#### Acceptance Test
1. If problem state for user is not correct, 'explanation list' button is disabled.
2. Clicking 'explanation list' button changes current page to explanation list page.

<br/>

#### Feature
F9-2. Sort explanations

#### Actor
who wants to find meaningful explanations.

#### Scenario
1. At explanation list page, user can sort explanations by clicking buttons. If the select sort button clicked, two buttons which are 'latest' and 'recommendation' appear.(default order: latest)
   - 1.1 Clicking 'latest' button sort explanations by latest.
   - 1.2 Clicking 'recommendation' button sort explanations in descending order by number of recommendations.

#### Acceptance Test
1. If 'select sort' button clicked, 'latest' button and 'recommendation' button have to be able to be found.
2. If 'latest' button clicked, make sure that the later one is more in front.
3. If 'recommendation' button clicked, make sure that the one with more recommendations is more in front.

<br/>

#### Feature
F9-3. Recommend explanation

#### Actor
Who wants to recommend explanations

#### Scenario
1. Clicking 'recommend' button at top of each explanation makes number of recommendations of the explanation increase by 1.
2. Clicked 'recommend' button, 'cancel recommendation' button replaces it.
3. Clicking 'cancel recommendation' button makes number of recommendations of the explanation decrease by 1.
4. Clicked 'cancel recommendation' button, 'recommend' button replace it.

#### Acceptance Test
1. Find number of recommendations increase by 1 when 'recommend' button clicked.
2. Find 'recommend button disappears and 'cancel recommendation' appears after clicking 'recommend' button.
3. Find number of recommendations decrease by 1 when 'cancel recommendation' button clicked.
4. Find 'recommend' button appears and 'cancel recommendation' disappears after clicking 'cancel recommendation' button.

<br/>

#### Feature
F9-4. Back to problem detail page

#### Actor
who want to return to problem detail page.

#### Scenario
1. At explanation list page, clicking 'back to problem detail page' button makes the user move to problem detail page.

#### Acceptance Test
1. Clicking 'back to problem detail page' button changes current page to problem detail page.

<br/>

## 10. Problem set write explanation page

#### Feature
F10-1. write explanation

#### Actor
Among correct answer, who want to write detailed explanation of problems

#### Scenario:
1. Unless user get 'correct' for the problem, 'write explanation' button do not appear.
2. At problem detail page, clicking 'write explanation' button makes the user move to explain problem page.
3. Appeared content of the problem, input area is given.
4. Clicking 'submit' button makes alert that is 'Submit successful' unless the input is empty. At the same time, user is moved to explanation list page.
   - 4.1 If the input is empty, 'Empty explanation cannot be submitted' appears, and there is no change in current change.

#### Acceptance Test
1. If problem state for user is not correct, 'write explanation' button is disabled.
2. Clicking 'write explanation' button changes current page to explain problem page.
3. If 'submit' button clicked, check content of input.
   - 3.1 If input is not empty, change current page to explanation list page.
   - 3.2 If input is empty, there is no change.

<br/>

#### Feature
F10-2. Back to problem detail page

#### Actor
who want to suspend writing explanation for problem.

#### Scenario
1. At explain problem page, clicking 'back to problem detail page' button makes the user move to problem detail page.

#### Acceptance Test
1. Clicking 'back to problem detail page' button changes current page to problem detail page.

<br/>

## 11. Decorate page

#### Feature
F11-1. Go to decorate page

#### Actor
Who want to go to decorate page

#### Scenario
1. At [3. Profile page], clicking 'decorate page' button makes the user move to decorate page. 
2. Decorate page contains appearance of user's city.

#### Acceptance Test
1. Clicking 'decorate' button changes current page to [11. Decorate page].

<br/>

#### Feature
F11-2. Back to profile page

#### Actor
who finished decorating.

#### Scenario
1. At decorate page, clicking 'back to profile page' button makes the user move to profile page.

#### Acceptance Test
1. Clicking 'back to profile page' button changes current page to profile page.

<br/>

## 12. Storage page

#### Feature
F12-1. Go to Storage page

#### Actor
Who want to go to Storage page

#### Scenario
1. At [11. Decorate page], clicking 'Storage page' button makes the user move to Storage page. 
2. Storage page contains entries of items user has.

#### Acceptance Test
1. Clicking 'storage' button changes current page to [12. Storage page].

<br/>

#### Feature
F12-2. Decorate city

#### Actor
Who want to decorate city

#### Scenario
1. At [12. Storage page], there are page buttons. Default page is 1. There are 8 items for each page. Clicking each page button show items in each page.
3. If user clicks any item, status of user's city and also appearance of it change according to what the user selected.

#### Acceptance Test
1. Clicking page button return 8 items it contains.
2. if any item is selected by clicking it, user's city will contain the feature of item.

<br/>

#### Feature
F12-3. Filter items in storage

#### Actor
Who want to find items in effective way

#### Scenario
1. At storage, there is 'select category' button. Clicking it shows buttons, 'all', 'theme', and other categories. (Default: all)
2. Clicking each button that appeared when 'select category' button find items with matching category and show them exclusively.

#### Acceptance Test
1. Clicking 'select sort method' button returns buttons which match to each category.
1. If category button clicked, only the items in the category are returned.

<br/>

#### Feature
F12-4. Sort items in storage

#### Actor
Who want to find items in effective way

#### Scenario
1. At storage, there is 'select sort method' button. Clicking it shows two buttons, 'latest' and 'alphabetical'. (Default: latest)
  - 2.1 Clicking 'latest' button sort items by latest.
  - 2.2 Clicking 'alphabetical' button sort items in alphabetical order.

#### Acceptance Test
1. Clicking 'select sort method' button returns 'latest' button and 'alphabetical' button.
1. If 'latest' button clicked, make sure that the later one is more in front.
2. If 'alphabetical' button clicked, make sure that they are sorted properly.

<br/>

#### Feature
F12-5. Back to decorate page

#### Actor
who finished selecting items.

#### Scenario
1. At storage page, clicking 'back to decorate page' button makes the user move to decorate page.

#### Acceptance Test
1. Clicking 'back to decorate page' button changes current page to decorate page.
<br/>

## 13. Store page

#### Feature
F13-1. Go to store page

#### Actor
Who want to go to store page

#### Scenario
1. At [12. Storage page], clicking 'storage page' button makes the user move to [13. Store page].

#### Acceptance Test
1. Clicking 'store' button changes current page to [13. Store page].

<br/>

#### Feature
F13-2. Buy Item

#### Actor
Who want to buy some items to decorate your city

#### Scenario
1. At store, there are page buttons. Default page is 1. There are maximum 8 items for each page. Clicking each page button show items in each page.
2. If user click any item, confirm appear.
   - 2.1 If user confirm, selected item is added to user's storage and user's money decrease.
   - 2.2 If user do not confirm, nothing changes.

#### Acceptance
1. Clicking page button return maximum 8 items it contains.
2. if any item selected by clicking and purchase is confirmed, make sure reducing the proper amount of user's money and new item added to storage.

<br/>

#### Feature
F13-3. Filter items in store

#### Actor
Who want to find items in effective way

#### Scenario
1. At store, there is 'select category' button. Clicking it shows buttons, 'all', 'theme', and other categories. (Default: all)
2. Clicking each button that appeared when 'select category' button find items with matching category and show them exclusively.

#### Acceptance Test
1. Clicking 'select sort method' button returns buttons which match to each category.
1. If category button clicked, only the items in the category are returned.

<br/>

#### Feature
F13-4. Back to storage page

#### Actor
who finished buying items.

#### Scenario
1. At store page, clicking 'back to storage page' button makes the user move to storage page.

#### Acceptance Test
1. Clicking 'back to storage page' button changes current page to storage page.

<br/>

## Sprint
|Feature #|Feature name|Sprint #|Progress|
|---|---|---|---|
| F1-1 | Sign in | **Sprint 2** | ![Progress](https://progress-bar.dev/0/) |
| F2-1 | Sign up | **Sprint 2** | ![Progress](https://progress-bar.dev/0/) |
| F3-1 | View user profile | **Sprint 2** | ![Progress](https://progress-bar.dev/0/) |
| F4-1 | Search problem sets | **Sprint 3** | ![Progress](https://progress-bar.dev/0/) |
| F5-1 | Make problem set | **Sprint 3** | ![Progress](https://progress-bar.dev/0/) |
| F6-1 | View each problem set | **Sprint 3** | ![Progress](https://progress-bar.dev/0/) |
| F7-1 | Solving problem | **Sprint 3** | ![Progress](https://progress-bar.dev/0/) |
| F7-2 | Back to problem detail page | **Sprint 3** | ![Progress](https://progress-bar.dev/0/) |
| F8-1 | Edit problem sets | **Sprint 4** | ![Progress](https://progress-bar.dev/0/) |
| F9-1 | Show explanation list | **Sprint 4** | ![Progress](https://progress-bar.dev/0/) |
| F9-2 | Sort explanations | **Sprint 4** | ![Progress](https://progress-bar.dev/0/) |
| F9-3 | Recommend explanation | **Sprint 4** | ![Progress](https://progress-bar.dev/0/) |
| F9-4 | Back to problem detail page | **Sprint 4** | ![Progress](https://progress-bar.dev/0/) |
| F10-1 | Write explanation | **Sprint 4** | ![Progress](https://progress-bar.dev/0/) |
| F10-2 | Back to problem detail page | **Sprint 4** | ![Progress](https://progress-bar.dev/0/) |
| F11-1 | Go to decorate page | **Sprint 5** | ![Progress](https://progress-bar.dev/0/) |
| F11-2 | Back to profile page | **Sprint 5** | ![Progress](https://progress-bar.dev/0/) |
| F11-1 | Go to storage page | **Sprint 5** | ![Progress](https://progress-bar.dev/0/) |
| F12-2 | Place items | **Sprint 5** | ![Progress](https://progress-bar.dev/0/) |
| F12-3 | Filter items in storage | **Sprint 5** | ![Progress](https://progress-bar.dev/0/) |
| F12-4 | Sort items in storage | **Sprint 5** | ![Progress](https://progress-bar.dev/0/) |
| F12-5 | Back to decorate page | **Sprint 5** | ![Progress](https://progress-bar.dev/0/) |
| F13-1 | Go to store page | **Sprint 5** | ![Progress](https://progress-bar.dev/0/) |
| F13-2 | Buy items | **Sprint 5** | ![Progress](https://progress-bar.dev/0/) |
| F13-3 | Filter items in store | **Sprint 5** | ![Progress](https://progress-bar.dev/0/) |
| F13-4 | Back to storage page | **Sprint 5** | ![Progress](https://progress-bar.dev/0/) |

<br/>
<br/>
<br/>

## User Interface Requirements
Entire user interface requirements can be found on [swpp2021-team13-User Interface Requirements.drawio](https://app.diagrams.net/#G1HSn1YNFDNVuT6Ec7wFJ6UxW-gtCcHiV6)
![user interface requirements](https://user-images.githubusercontent.com/38944425/137565750-29cf6d4b-c727-41a0-90dc-a0bbbe0ff494.png)
![1\. Welcome page](https://user-images.githubusercontent.com/38944425/137565777-9e5dbf13-1297-4b25-b4c9-b7ecb34b4b86.png)
![2\. Sign up page](https://user-images.githubusercontent.com/38944425/137565776-7eeb043b-f1b1-45e6-be04-0e2f13188738.png)
![3\. Profile page](https://user-images.githubusercontent.com/38944425/137565774-5ff46580-0f82-42cb-8e0b-69ec0b6bcfe7.png)

<br/>
<br/>
<br/>

