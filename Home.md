# ProbLoom

## Requirements and Specification Document

### Document Revision History

       Rev. 1.0 2021-10-XX – initial version

### Team Information
|Name|Student_ID|Github_ID|
|---|---|---|
|JeonHyeong Lee|2014-16200|Zagoshipda|
|SangWon Beak|2016-12632|TLB-MISS|
|MyeongSeop Jeon|2017-11655|clarkindy|
|JongHyon Kim|2019-14461|mman3|

<br/>
<br/>
<br/>

## Abstract

 Studying is very important in life, but a lot of people also think it is such a burden. Here, ProbLoom can help you. ProbLoom is an educational web service that helps self-directed learning. Don’t be bored, have fun. Create your own problem sets for various fields of study and add your solution. When you finish studying, you can solve your own problem sets to check the level of understanding. You can also share your problem set with others. Tag your problem with suitable fields such as history, language, mathematics, science, and so on. If you 'open' the problem set, other people can solve your problem set. Of course, you can also solve other people's 'open' problem sets, too. You can make comments to each problem set and this will help you discuss with others. Enjoy and motivate yourself with our unique rewarding system. You will get some points by solving problems correctly. You can get unique badges according to your achievements and you can check them on your profile. You can also decorate your profile with various items in our item store. Through ProbLoom, you will be able to actively study like playing a game.

<br/>
<br/>
<br/>

## Customer

Learning is generally considered as an activity which involves consistent and tedious effort. On many occasions, people ambitiously decide to learn something they want, only to find themselves giving up with various reasons. *ProbLoom* can be used by all people who want to learn new subjects by making and solving problems. However, we specifically target people who are also trying other studying methods, with little or no effect.


## Competitive Landscape

There are several services in the market where people can share and solve problems. However, they mostly focus on solving existing problems. In this section, we provide examples of such services. Then we show how *ProbLoom* is intended to be different from those services.

### *QANDA*

[*QANDA*](https://qanda.ai) is a learning platform where students can share problems and receive their solutions and explanations from tutors. A student can submit a problem, which is compared with existing problems in the database. The student can find the answer if the solution is available in the database. Students can also ask questions if they are unsatisfied with the answers or need more explanations. Tutors can answer the questions to get monetary rewards. In *QANDA*, those who submit problems and solve problems are strictly divided; one cannot both make and solve problems. Also, their services are primarily focused on pre-calculus mathematics problems.

### *Chegg*

[*Chegg*](https://www.chegg.com) originally started as a textbook rental platform, but it is now more known with their knowledge base of solutions to college textbook problems. With a monthly fee, students can subscribe to their service which gives access to their database of textbook solutions. Subscribers can also submit questions which are answered by fellow users. Their services primarily focus on problems from college textbooks and homeworks.

### Our Focus

We believe that one can learn via making problems as well as solving problems. By making problems and explaining their solutions, one can learn what cannot be learned from merely solving problems. Unlike the competitors mentioned above, where problems are brought from outside sources, we encourage the users to make their own problems.

We also believe that the reason why learning is so tedious is partly because there is not enough immediate reward for the learner's effort. We provide rewards to their effort with elements of games. Unlike the competitors, which mainly focus on rewarding solvers, we try to reward learners.

<br/>
<br/>
<br/>

## User Stories

### user stories for the previous sprints and those for the current sprint.
### user stories that you plan to get to in future sprints

<br/>

### Feature
sign up
### Scenario
1. When user first come in, sign up button and sign in button appear.<br/>
2. If clicked sign up button, sign up box appears.<br/>
3. Sign up box includes email, password, username, and confirm button.<br/>
### Acceptance tests
1. Email rule : …
2. Password rule : …
3. Id rule : …
4. If all done correctly, redirect to first page.

### Feature
sign in
### Scenario
1. When user first come in, sign up button and sign in button appear.
2. If clicked sign in button, sign in box appears.
3. Type in username or email, and password.
### Acceptance tests
1. If username or email, and password matches with user database, log in
2. If not, stay in the page and notify the incorrect error.

### Feature
make problem set (problem & solution)
### Scenario
1. User click the make problem button.
2. Route to make problem page.
3. Make problem page includes 
  - A. problem set name [input or textarea tag]
  - B. problem set scope (open to public or not) [select tag]
  - C. problem set tag (choose field of study) [select tag]
  - D. problem set type (multiple choice question, etc) [select tag]
  - E. problem statement [input or textarea tag]
  - F. solution statement [input or textarea tag]
  - G. problem set difficulty (level 1 to 5) [select tag]
4. Press confirm button to complete.
### Acceptance tests
1. Rules for A … G 




<br/>
<br/>
<br/>

## User Interface Requirements



<br/>
<br/>
<br/>

**Requirements grading guidelines:**<br />
These are the grading guidelines that staff will use to evaluate your document.


| Max Points | Content |
|------------|---------|
| 5 | Do the requirements state the customers needs? |
| 5 | Competitive analysis |
| 5 | Do the requirements avoid specifying a design (customer-specified design elements are allowed) ? |
| 5 | Do you believe all parts are possible to implement? |
| 5 | Is the project scope big enough? |
|   | **Completeness** |
| 20| Are the user stories written in sufficient detail to allow for design and planning? |
| 5 | Do the user stories have acceptance tests ? |
| 5 | Do the user stories mention error conditions and required behavior ? |
| 5 | Are there sufficient user stories for the first iteration? |
| 5 | Is there a discussion of the stories for future iterations ? |
| 20 | Are the User Interface Requirements given with some detail? Are there some sketches, mockups?|
| | **Clarity** |
| 5 | Is the document carefully written, without typos and grammatical errors? |
| 5 | Is each part of the document in agreement with all other parts? |
| 5 | Are all items clear and not ambiguous? (Minor document readability issues should be handled off-line, not in the review, e.g. spelling, grammar, and organization).|

