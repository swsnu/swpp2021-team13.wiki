# ProbLoom

## Requirements and Specification Document

### Document Revision History

| Version number | YYYY-MM-DD-DAY | Comment |
|---|---|---|
| 2.0 | 2021-10-30-SAT | Project requirements and specification (user stories, user interface requirements) |

### Team Information

| Name            | Student ID | Github ID    |
|-----------------|------------|--------------|
| JeonHyeong Lee  | 2014-16200 | `Zagoshipda` |
| Sangwon Beak    | 2016-12632 | `TLB-MISS`   |
| Myeongseop Jeon | 2017-11655 | `clarkindy`  |
| JongHyon Kim    | 2019-14461 | `mman39`      |

---

## Abstract

Studying is very important in life, but a lot of people also think it is such a burden. Here, ProbLoom can help you. ProbLoom is an educational web service that helps self-directed learning. Don’t be bored, have fun. Create your own problem sets for various fields of study and add your solution. When you finish studying, you can solve your own problem sets to check the level of understanding. You can also share your problem set with others. Tag your problem with suitable fields such as history, language, mathematics, science, and so on. If you 'open' the problem set, other people can solve your problem set. Of course, you can also solve other people's 'open' problem sets, too. You can make comments to each problem set and this will help you discuss with others. Enjoy and motivate yourself with our unique rewarding system. You will get some points by solving problems correctly. You can get unique badges according to your achievements and you can check them on your profile. You can also decorate your profile with various items in our item shop. Through ProbLoom, you will be able to actively study like playing a game.


## Customer

Learning is generally considered as an activity which involves consistent and tedious effort. On many occasions, people ambitiously decide to learn something they want, only to find themselves giving up with various reasons. ProbLoom can be used by all people who want to learn new subjects by making and solving problems. However, we specifically target people who are also trying other studying methods, with little or no effect.


## Competitive Landscape

There are several services in the market where people can share and solve problems. However, they mostly focus on solving existing problems. In this section, we provide examples of such services. Then we show how ProbLoom is intended to be different from those services.

### *QANDA*

[*QANDA*](https://qanda.ai) is a learning platform where students can share problems and receive their solutions and explanations from tutors. A student can submit a problem, which is compared with existing problems in the database. The student can find the answer if the solution is available in the database. Students can also ask questions if they are unsatisfied with the answers or need more explanations. Tutors can answer the questions to get monetary rewards. In *QANDA*, those who submit problems and solve problems are strictly divided; one cannot both make and solve problems. Also, their services are primarily focused on pre-calculus mathematics problems.

### *Chegg*

[*Chegg*](https://www.chegg.com) originally started as a textbook rental platform, but it is now more known with their knowledge base of solutions to college textbook problems. With a monthly fee, students can subscribe to their service which gives access to their database of textbook solutions. Subscribers can also submit questions which are answered by fellow users. Their services primarily focus on problems from college textbooks and assignments.

### *Stack Overflow*

[*Stack Overflow*](https://stackoverflow.com/) is one of the largest public platforms that people can question & answer about computer programming. It is a community-based space to find and contribute answers to technical questions. Users can get some badges and reputation based on their activities.

### Our Focus

We believe that one can learn via making problems as well as solving problems. By making problems and explaining their solutions, one can learn what cannot be learned from merely solving problems. Unlike the competitors mentioned above, where problems are brought from outside sources, we encourage the users to make their own problems.

We also believe that the reason why learning is so tedious is partly because there is not enough immediate reward for the learner's effort. We provide rewards to their effort with elements of games. Unlike the competitors, which mainly focus on rewarding solvers, we try to reward learners.


## Project overview

| Page # | Page name |
|--------|---|
|      1 | Welcome page |
|      2 | Sign up page |
|      3 | Profile page |
|      4 | Problem set search page |
|      5 | Problem set create page |
|      6 | Problem set detail page |
|      7 | Problem set solve page |
|      8 | Problem set edit page |
|      9 | Problem set explanation list page |
|     10 | Problem set write explanation page |
|     11 | Decorate page |
|     12 | Inventory page |
|     13 | Shop page |

![storyboard_summary](https://user-images.githubusercontent.com/38944425/137577121-2e182082-50f0-47b7-a2dd-78f37d19b28c.png)


## User Stories

## 1. Welcome page

### Feature 1-1. Sign in

#### Actor

Registered user who want to use ProbLoom

#### Scenario

1. When the user accesses ProbLoom, 'Welcome' page shows up. 'Sign In' box, and 'Sign Up' button appears.
2. 'Sign In' box includes username or email field, password field, and 'Sign In' button.
3. When the user types in all the fields in the box correctly and click 'Sign In' button, the user can sign in. After signing in, the user is redirected to 'Problem set search' page.
4. The valid form of username, email, and password is as follows:
* Username: A string of 1 to 30 characters including uppercase and lowercase letters, numbers, '_', and '-'.
* Email: characters(except for whitespace and '@') @ characters(except for whitespace, '@' and '.') . 2-3 alphabets (. 2-3 alphabets _optional_)
* Password: A string of 8 to 20 characters including uppercase and lowercase letters, numbers, '~', '!', '@', '#', '$', '%', '^', '&', and '*'.
5. If a user wants to sign up for ProbLoom, user can click the 'Sign Up' button.

#### Acceptance tests

1. - Given the user has filled out the fields with valid email or username, and password
   - Given the given credentials matches the user database
   - When the user clicks the 'Sign In' button
   - The user is redirected to 'Problem set search' page
2. - Given the user has filled out the fields with valid email or username, and password
   - Given the given credentials does not match the user database
   - When the user clicks the 'Sign In' button
   - The user should see the following alert message '_Incorrect username/email or password_'
   - Then the user should remain in the Welcome page
3. - Given the user has filled out the fields with invalid email, password, or username
   - When the user clicks the 'Sign In' button
   - The user should see the following alert message: '_Invalid username/email or password_'
   - Then the user should remain in the Welcome page
4. - When the user clicks the 'Sign Up' button
   - The user is redirected to 'Sign up' page


## Feature 2. Sign up page

### Feature 2-1. Sign up

#### Actor

Unregistered user who want to use ProbLoom

#### Scenario

1. When the user accesses 'Sign up' page, 'Sign up' box and 'Sign In' button appears.
2. 'Sign up' box includes username field, email field, password field, confirm password field, and 'Sign Up' button.
3. When the user types in all the fields in the box correctly and click 'Sign Up' button, the user can sign up.

#### Acceptance Tests

1. - Given the user has filled out the fields with valid username, email, and password(and confirm password field)
   - When the user clicks the 'Sign Up' button
   - The user should see the following alert message: _'Account created'_
   - Then the user is redirected to the 'Welcome' page
2. - Given the user has filled out the fields with invalid username, email, and password
   - When the user clicks the 'Sign Up' button
   - The user should see the following alert message: _'You can't sign up. There are invalid username/email or password'_
   - Then the user should remain in the 'Sign up' page
3. - Given the user has filled out the fields with valid username, email, and password
   - But, the password field and the confirm password field do not match.
   - When the user clicks the 'Sign Up' button
   - The user should see the following alert message: _'You can't sign up. Passwords do not match.'_
   - Then the user should remain in the 'Sign up' page
4. - Given the user has filled out the fields with valid username, email, and password
   - When the username or email already exists in the database.
   - When the user clicks the 'Sign Up' button
   - The user should see the following alert message: _'Username already exists!'_ or _'Email already exists!'_
     Two messages need to appear at the same time, the message for email takes precedence.
   - Then the user should remain in the 'Sign up' page
5. - When the user clicks the 'Sign in' button
   - Then the user is redirected to the 'Welcome' page

## 3. Profile page

### Feature 3-1. View user profile summary

#### Actor

Registered User who want to get summary about themselves

#### Scenario: Access the profile page

1. Assume that the user is signed in, and is on an arbitrary page.
2. On the navigation bar of the page, the user can find a drop-down whose label contains their username.
3. When the user clicks the drop-down, the user can find 'view profile' button.
4. When the user clicks the 'view profile' button, the user is directed to their 'Profile' page.

#### Scenario: View the summary of the user

1. The 'Profile' page consists of one or more tabs. When the user accesses a 'Profile' page, the default tab they see is the 'Summary' tab.
2. On the upper part of the page, user can see their username and email. The user can also find their introduction, which is a text describing the user, if they have written one.

#### Acceptance Tests

1. - Given a signed in user is on an arbitrary page
   - When the user clicks 'view profile' button
   - The user should be redirected
   - And see a tab called 'Summary' which shows their username and email
2. - Given the user is on 'Summary' tab
   - The user should see the introduction if they have written one
   - The user should see the button labeled 'edit introduction' if they have written an introduction
   - The user should see the button labeled 'write an introduction' if they have not written an introduction

### Feature 3-2. Edit user profile summary

#### Actor

Registered User who want to edit summary about themselves

#### Scenario: Edit the summary of the user

1. Below the username, email, and introduction, there is a button labeled 'edit introduction' or 'write an introduction if user have not written introduction yet. 
2. When the user clicks it, an input text box appears where the introduction should have been, and confirm button and cancel button appears where 'edit introduction' button was. 
3. Then, the user can modify the introduction and either save the change or roll back to previous introduction.

#### Acceptance Tests

1. - Given the user is on 'Summary' tab
   - When the user clicks the button to modify their introduction
   - And the user writes a new introduction
   - If the user clicks confirm button, then the user should see the new introduction
   - If the user clicks cancel button, then the user should see the previous introduction
   - If the user clicks cancel button after modifying the introduction, then the user should be asked to confirm the discard of changes before the user see the previous introduction
     - If the user does not confirm, the user should be able to resume modifying the introduction

### Feature 3-3. View user profile statistics

#### Actor

Registered User who want to get statistics about themselves

#### Scenario: View the statistics of the user

1. There is also a 'Statistics' tab, which shows various statistics about the user's activity in ProbLoom, such as the 'account age', which is the time passed since the user signed up.

#### Acceptance Tests

1. - Given the user is on 'Summary' tab
   - When the user clicks the 'Statistics' tab
   - The active tab should be changed from 'Summary' tab to 'Statistics' tab
   - And the user should be able to see their 'account age'

## User Stories for the Future

## 4. Problem set search page

### Feature 4-1. Search problem sets

#### Actor

Problem solver who wants to find new problems, or problem creator who wants to see their own problems.

#### Scenario: Perform the search

1. Assume that user is signed in, and is on 'Problem set search' page.
2. The user can find the titles of each open problem set, which are listed by the most recent ones. At the top of the page, there is a search bar consisting of keywords field, 'detail' drop-down, 'search' button, 'tag' button, and 'sort' drop-down.
3. When the user fills in the keywords field and clicks 'search' button, the list of problem sets are changed to the list of problem sets which contain any of the keywords the user provided in the search bar.

#### Scenario: Specify what to search

1. Assume that user is signed in, is on 'Problem set search' page, and is using the search bar.
2. In the search bar, user can search problem sets by title and content. If user clicks the 'detail' drop-down, the user can determine two fields. The first field is the range to which the search term will be applied, which is as follows: ‘title + content’, ‘title’, ‘content’ (default: 'title + content'). The second field is a field that selects between 'open' or 'own' (default: open). When 'open' is selected, the search is done against open problems. When 'own' is selected, the search is done against the problems the user has created.
3. When user presses the 'tag' button, a list of detailed tags is displayed. The user can select one or more tags to limit the search results to problems containing any of the selected tags. When no tags are selected, the search results are not limited by tags. When the user clicks an unselected tag, the tag is selected. Some tags have a list of child tags assigned to it. When user selects a tag, if its child tags exist, they are listed on the right side of the tag. Then user can select one or more child tags to exclude problems in the search result which contain the parent tag but does not contain any of the selected child tags. When no child tags are selected, the search result is not limited by child tags. When the user clicks the selected tag once more, the selected tag is canceled.
3. When the user fills in the keywords field and click 'search' button, the list of problem sets are changed to reflect the search result.

#### Scenario: Sort the search results

1. Assume that user is signed in, is on 'Problem set search' page, and is using the search bar.
2. By clicking the 'sort' drop-down, user can select one of the following options to sort problem sets: 'date', 'solved person', 'recommendations' (default: date). 'Date' sorts the problem sets by the most recently modified ones. 'Solved person' sorts by the problem sets with the largest number of solved persons. 'Recommendations' sorts by the problem sets with the largest number of recommendations.
3. When the user selects one of the options in 'sort' drop-down, the list of problem sets are sorted by the selected criteria.

#### Acceptance Test

1. If the user presses the 'search' button without entering anything into the search bar, the default page is displayed.
2. If user enters a search term in the search bar and click the 'search' button, problem sets with title (or content if user selects 'content' in 'detail' drop-down) containing the search term are listed.
3. If user selects 'own' in 'detail' drop-down then presses the 'search' button, user will be searched among the problem sets they have created.
4. After selecting tags, click the confirm button below to apply the selected tag. but if user clicks the cancel button below or click the 'tag' button again, the selected tags are not applied.
5. After clicking confirm button in tag list, if user enters a search term again and press 'search' button, problem sets to which the tag is applied are listed.
6. If user selects a sorting method in 'sort' drop-down then presses the 'search' button, problem sets to which the sorting method is applied are listed.
7. If user clicks the title of a listed problem, user will be redirected to the 'detail' page of the problem set.


## 5. Problem set create page

### Feature 5-1. Make problem set (problem & solution)

#### Actor

Problem creator who wants to create new problems

#### Scenario

1. Assume that user is signed in, and is on 'Problem set search' page.
2. When user clicks the 'make problem' button, They are redirected to 'Problem set create' page.
3. 'Problem set create' page includes
   - problem set name
   - problem set scope (open to public or not)
   - problem set tag (choose field of study)
   - problem set type (multiple choice question, etc)
   - problem statement
   - solution statement
   - problem set difficulty (level 1 to 5)
4. When user fills all the fields and clicks confirm button, the problem set is generated.

#### Acceptance tests

1. When user fills in all the fields with valid values and clicks confirm button, the problem set should be generated and user should be sent back to 'Problem set search page'.
2. When user clicks confirm button without providing valid values in all fields, the user should be notified of the error and remain in the 'Problem set create page'.
2. When user clicks 'back' button, user should be sent back to 'Problem set search page' without making a problem set.


## 6. Problem set detail page

### Feature 6-1. View each problem set

#### Actor

User who wants to view each problem set.

#### Scenario

1. Assume that the user is signed in, and is on 'Problem set detail' page.
2. On 'Problem set detail' page, the problem set's title, content, comments, 'solve problem' button, 'back' button, 'comment' button, and comment input box are displayed.
3. If the user has created this problem set, the 'edit prop' and 'delete prop' buttons are displayed at the top. However, if it is an open problem set, the 'delete prop' button is not displayed.
4. If the user who created this problem set or the user who solved this problem set, the 'explanations' button is displayed.
5. In each comment field, the username and contents of the user who wrote the comment are displayed. If the user on this page is the user who wrote the comment, the 'edit comment' and 'delete comment' buttons are displayed next to the username.

#### Acceptance Test

1. When user clicks the 'solve problem' button, user will be redirected to the 'Problem set solve' page.
2. When user who created this problem set clicks the 'edit prop' button, user will be redirected to the 'Problem set edit' page.
3. When user who created this problem set clicks the 'delete prop' button, a warning message "Are you sure you want to delete this problem set?" pops up. When the confirm button is pressed, the problem set is deleted and the user is redirected to the user page.
4. When user who created this problem set or the user who solved this problem set clicks the 'explanations' button, user will be redirected to the 'Problem explain' page.
5. When the user inputs a comment in the comment input box and presses the 'comment' button, the comment is posted.
6. When user who wrote a specific comment clicks the 'delete comment' button of it, a warning message "Are you sure you want to delete this comment?" pops up. When the confirm button is pressed, the comment is deleted.
7. When user who wrote a specific comment clicks the 'edit comment' button of it, user can edit it in the comment input box.


## 7. Problem set solve page

### Feature 7-1. Solve problem

#### Actor

Problem solver who want to try problems

#### Scenario

1. Assume that the user is signed in, and is on 'Problem set detail' page.
2. When the user clicks 'solve problem' button, the user is sent to 'Problem set solve' page.
3. The user can see the content of problem, and the answer area. The content of answer area depends on the type of the problem.
   1. A list of options appears on answer area if it is a multiple choice problem. The user can click an answer to choose it.
   2. Input text box appears on answer area if it is a subjective problem. The user can write their answer in input.
4. When the user clicks the 'submit' button, result will be shown according to the correctness of the answer. After the user acknowledges the result, user is sent back to 'Problem set detail' page.
5. When the user clicks the 'back' button, the user is prompted to leave the page. After the user confirms, the user is sent back to 'Problem set detail' page.
6. If the user has submitted the answer in 'Problem set solve' page, the problem state of the corresponding problem in 'Problem set detail' is updated accordingly.

#### Acceptance Test

1. Clicking 'solve problem' button changes current page to 'Problem set solve' page.
2. If the problem type is multiple choice, multiple buttons appear.
3. If the problem type is subjective, input area appears.
4. Clicking 'submit' button changes current page to 'Problem set detail' page.
5. With right answer, state of the problem for user changes to 'correct'.
6. With wrong answer, state of the problem for user changes to 'incorrect' if the state was 'unsolved'.


## 8. Problem set edit page

### Feature 8-1. Edit problem sets

#### Actor

Problem creator who wants to edit their own problem set

#### Scenario

1. Assume that the user is signed in, and is on 'Problem set detail' page.
2. When the user clicks the 'edit prop' button, the user is redirected to the 'Problem set edit' page.
3. The 'Problem set edit' page is almost the same as the 'Problem set create' page. However, existing problems in the problem set are displayed as they are.
4. There is a list of problem numbers at the top of the page. There is a confirm button at the bottom of the page.
5. When user edits the problem set and clicks the confirm button, the problem set is edited.
6. When user clicks the 'back' button, the problem set is not edited. If user has made changes to the problem set, the user is prompted to confirm their choice.
7. After the user clicks the confirm button or clicks 'back' button and confirms their choice, the user is sent back to the 'Problem set search' page.

#### Acceptance Test

1. When user selects a problem number, the problem with that number is displayed.
2. Click the 'edit' button to apply the edit and redirect to the 'Problem set detail' page.


## 9. Problem set explanation list page

### Feature 9-1. Show explanation list

#### Actor

Problem solver who wants more detailed explanation or opinions, or problem creator who wants to see how others have solved the problem.

#### Scenario: Show explanations

1. Assume that the user is signed in, and is on 'Problem set detail' page.
2. In 'Problem set detail' page, 'Explanations' button of a problem appears only if its problem state is 'correct'. When the user clicks the 'Explanations' button, the user is sent to the 'Problem set explanation list' page.
3. The user can see the list of explanations about the problem, written by the problem's creator or others who have solved the problem.
4. The user can also see the 'back' button. When the user clicks the 'back' button, the user is sent back to the 'Problem set detail' page.

#### Scenario: Sort explanations

1. Assume that the user is signed in, and is on 'Explanations list' page.
2. On 'Problem set explanation list' page, user can sort explanations by clicking 'select sort method' button. If the 'select sort method' button is clicked, two buttons called 'latest' and 'recommendations' (default: 'latest') appear.
   1. Clicking 'latest' button sort explanations by latest explanations.
   2. Clicking 'recommendations' button sort explanations in descending order by number of recommendations.

#### Acceptance Test

1. - When user is changing the sorting order of explanations,
   - If 'select sort method' button is clicked, 'latest' button and 'recommendations' button appear.
   - If 'latest' button is clicked, make sure that the later one is more in front.
   - If 'recommendations' button is clicked, make sure that the one with more recommendations is more in front.
2. - Clicking 'back' button should change current page to 'Problem set detail' page.
3. - When user tries to see the list of explanation of a problem set,
   - If problem state for user is not 'correct', 'Explanations' button is disabled.
   - Clicking 'Explanations' button changes current page to 'Problem set explanation list' page.


### Feature 9-2. Recommend explanation

#### Actor

Problem solver or problem creator who wants to recommend explanations

#### Scenario

1. Assume that the user is signed in, and is on 'Explanations list' page.
2. The user can find a 'recommend' button at the top of each explanation.
3. When the user clicks 'recommend' button of an explanation, its number of recommendations increase by 1. Also, the 'recommend' button is replaced by 'cancel recommendation' button.
4. When the user clicks 'cancel recommendation' button of an explanation, its number of recommendations decrease by 1. Also, the 'cancel recommendation' button is replaced by 'recommend' button.

#### Acceptance Test

1. Find number of recommendations increase by 1 when 'recommend' button clicked.
2. Find 'recommend button disappears and 'cancel recommendation' appears after clicking 'recommend' button.
3. Find number of recommendations decrease by 1 when 'cancel recommendation' button clicked.
4. Find 'recommend' button appears and 'cancel recommendation' disappears after clicking 'cancel recommendation' button.


## 10. Problem set write explanation page

### Feature 10-1. Write explanation

#### Actor

Problem solver or problem creator who want to write a detailed explanation about the answer to the problem they have solved or created, respectively

#### Scenario

1. Assume that the user is signed in, and is on 'Problem set explanation list' page.
3. When the user clicks 'write an explanation' button, the user is sent to 'Problem set write explanation' page.
4. The user can see the content and answer of the problem, and an input text box to write an explanation to the answer. If the user has written an explanation to the problem before, it is shown in the input text box.
5. When the user fills in the text box and click the 'submit' button, the user can see the message 'Submit successful'.
   1. If the input is empty, 'Empty explanation cannot be submitted' appears, and no changes are made.
6. When user clicks the 'back' button, the explanation is not edited. If user has made changes on 'Problem set write explanation' page, the user is prompted to confirm their choice.
7. After the user clicks the 'submit' button or clicks 'back' button and confirms their choice, the user is sent back to the 'Problem set explanation list' page.

#### Acceptance Test

1. If problem state for user is not correct, 'write an explanation' button is disabled.
2. Clicking 'write an explanation' button changes current page to 'Problem set explanation list' page.
3. If 'submit' button is clicked, check content of input.
   1. If input is not empty, change current page to 'Problem set explanation list' page.
   2. If input is empty, there is no change.
4. Clicking 'back' button changes current page to 'Problem set explanation page'.


## 11. Decorate page

### Feature 11-1. Go to decorate page

#### Actor

Registered user who want to decorate their profile page

#### Scenario

1. Assume that the user is signed in, and is on their 'Profile' page.
2. When the user clicks 'city' tab on the page, the user is sent to 'Decorate' page. 'Decorate' page contain appearance of user's city.

#### Acceptance Test

1. Clicking 'city' button changes current page to 'Decorate' page.


## 12. Inventory page

### Feature 12-1. Store items in inventory

#### Actor

Decorator who wants to place items they have

#### Scenario: Place an item from the inventory

1. Assume that the user is signed in, and is on the 'Decorate' page.
2. On 'Decorate' page, clicking 'Inventory' button shows 'Invnetory' page with items which user has.
3. On 'Storage'' page, there are page buttons. Default page is 1. There are at most 8 items for each page. Clicking each page button show items on each page.
4. When user clicks any item, status of user's city and also appearance of it change according to what the user selected.

#### Scenario: Search items in inventory

1. Assume that the user is signed in, and is on the 'Inventory' page.
2. On 'Inventory' page, there is 'select sort method' button. Clicking it shows two buttons, 'latest' and 'alphabetical' (default: latest).
   1. Clicking 'latest' button sort items by the latest purchased ones.
   2. Clicking 'alphabetical' button sort items in alphabetical order.
3. On 'Inventory', there is 'select category' button. Clicking it shows buttons, 'all', 'theme', and other categories. (Default: all)
   1. Clicking each button that appeared when 'select category' button find matched items and show them exclusively.


#### Acceptance Test

1. - Given the user is on 'Decorate' page,
   - If 'inventory' button clicked, new window with inventory appears.
   - Clicking page button return 8 items it contains.
   - An item is added to city in proper place after clicking entry in inventory.
2. - When the user is viewing list of items,
   - If 'select sort method' button clicked, two buttons, 'latest' and 'alphabetical' button, appear.
   - If 'latest' button clicked, make sure that the later one is more in front.
   - If 'alphabetical' button clicked, make sure that they are sorted properly.
   - If 'select category' button clicked, some buttons that indicate categories appear.
   - If any category button clicked, only items with matched category appear.


## 13. Shop page

### Feature 13-1. Buy items in shop

#### Actor

Decorator who want to buy some items to decorate their city

#### Scenario: Buy an item

1. Assume that the user is signed in, and is on the 'Inventory' page.
2. On 'Inventory' page, clicking 'shop' button makes the user move to 'Shop' page.
3. On 'Shop' page, there are page buttons. Default page is 1. There are maximum 8 items for each page. Clicking each page button show items on each page.
4. If user click any item, confirm button appear.
   1. If user confirm, selected item is added to user's inventory and user's money decrease.
   2. If user do not confirm, nothing changes.

#### Scenario: Search items in shop

1. Assume that the user is signed in, and is on the 'Shop' page.
3. On 'Shop', there is 'select category' button. Clicking it shows buttons, 'all', 'theme', and other categories. (Default: all)
   1. Clicking each button that appeared when 'select category' button find matched items and show them exclusively.

#### Acceptance Test

1. - When the user is in 'Inventory' page, clicking 'shop' button changes current page to 'Shop' page.
2. - Given that the user is in 'Shop' page,
   - Clicking page button should return maximum 8 items it contains.
   - If any item selected by clicking and purchase is confirmed, make sure reducing the proper amount of user's money and new item added to inventory.
3. - When the user is viewing list of items,
   - If 'select category' button clicked, some buttons that indicate categories appear.
   - If any category button clicked, only items with matched category appear.

## Sprint

|Feature #|Feature name|Sprint #|Progress|
|---|---|---|---|
| 1-1 | Sign in | **Sprint 2** | ![Progress](https://progress-bar.dev/80/) |
| 2-1 | Sign up | **Sprint 2** | ![Progress](https://progress-bar.dev/80/) |
| 3-1 | View user profile summary | **Sprint 2** | ![Progress](https://progress-bar.dev/80/) |
| 3-2 | Edit user profile summary | **Sprint 2** | ![Progress](https://progress-bar.dev/80/) |
| 3-3 | View user profile statistics | **Sprint 2** | ![Progress](https://progress-bar.dev/80/) |
| 3-0 | Access user profile | **Sprint 3** | ![Progress](https://progress-bar.dev/0/) |
| 4-1 | Search problem sets | **Sprint 3** | ![Progress](https://progress-bar.dev/0/) |
| 5-1 | Make problem set | **Sprint 3** | ![Progress](https://progress-bar.dev/0/) |
| 6-1 | View each problem set | **Sprint 3** | ![Progress](https://progress-bar.dev/0/) |
| 7-1 | Solving problem | **Sprint 3** | ![Progress](https://progress-bar.dev/0/) |
| 8-1 | Edit problem sets | **Sprint 3** | ![Progress](https://progress-bar.dev/0/) |
| 9-1 | Show explanation list | **Sprint 4** | ![Progress](https://progress-bar.dev/0/) |
| 9-2 | Recommend explanation | **Sprint 4** | ![Progress](https://progress-bar.dev/0/) |
| 10-1 | Write explanation | **Sprint 4** | ![Progress](https://progress-bar.dev/0/) |
| 11-1 | Go to decorate page | **Sprint 5** | ![Progress](https://progress-bar.dev/0/) |
| 12-1 | Store items in inventory | **Sprint 5** | ![Progress](https://progress-bar.dev/0/) |
| 13-1 | Buy items in shop | **Sprint 5** | ![Progress](https://progress-bar.dev/0/) |

## User Interface Requirements

Entire user interface requirements can be found on [swpp2021-team13-User Interface Requirements.drawio](https://app.diagrams.net/#G1HSn1YNFDNVuT6Ec7wFJ6UxW-gtCcHiV6)
![user interface requirements](https://user-images.githubusercontent.com/77427895/138702469-23ca416f-498e-42c9-888d-d84e145e8776.png)
![1\. Welcome page](https://user-images.githubusercontent.com/77427895/138702113-973f595a-2ff4-44d4-b8b8-9e61e8668027.png)
![2\. Sign up page](https://user-images.githubusercontent.com/77427895/138702262-add5cf24-fb3d-49c3-abbe-bcd8196e0142.png)
![3\. Profile page](https://user-images.githubusercontent.com/38944425/137577116-8a167d84-314a-41f9-9b6c-0b2c064b515f.png)
