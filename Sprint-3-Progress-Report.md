# Sprint 3 Progress Report

Team 13, SWPP Fall 2021

## Product Information

The branch [sprint3](https://github.com/swsnu/swpp2021-team13/tree/sprint3) includes all of our progress in Sprint 3. The instructions for running and testing the application is included in `README.md` file in the root directory.

## Main Difficulties

### Technical Issues

We adopted [Semantic UI](https://semantic-ui.com/) this sprint. One of the features of Semantic UI is that we can pass React props from Semantic UI components to the HTML elements inside the component. Since we use Enzyme for our front-end tests, this broke a significant portion of our front-end tests, since the mentioned feature doubled our number of elements in the Enzyme wrappers, which were made with CSS selectors.

After our last Sprint, we acknowledged the importance of specifying our API more thouroughly. Therefore, we made a new document, called "API Specification", which can be considered as part of the Design and Planning document. However, there were too many things to write for our specification to be usable. Also, we are concerned that if we want to change some part of our design, we might have to update a significant portion of our document, and we are very likely to left some part as mistake.

### Organizational Issues

Our teammates turned out to be too busy. With three of us taking more than 17 credits and the remaining one preparing two thesis papers this semester, there simply was not enough time for us to spend enough time for this project. In the beginning of this sprint, there was a consensus among us that we are not able to implement the decoration-related features. In the following sprint, we will revise our implementation plan to be more realistic for us.

## Features not Implemented as Planned

Problem Set Solve and Problem Set Edit pages were assigned to Myeongseop Jeon, who instead adopted Semantic UI to the project and acted as Sprint Master. Problem Set Solve was not implemented at all. Problem Set Edit page was partially implemented. Problem Set Create, Problem Set Edit, and Profile pages are not fully integrated with Semantic UI. All features not implemented will be pushed to Sprint 4, and we will choose the features we will give up on next Tuesday (2021-11-16).

## Contribution

- Jeonhyeong Lee: user statistics in Profile page, Problem Set Create and Problem Set Edit pages

- Sangwon Beak: Problem Set Detail page, states regarding to comments

- Myeongseop Jeon: design documents, preparation for midterm presentation, Semantic UI integration

- Jonghyeon Kim: Problem Set Search page

## Tests

We have used Django's test module in back-end tests, and Jest, Enzyme, and Testing Library for front-end tests. We did manual tests for integration tests as of now (which therefore is not included in the coverage report).

## Coverage Report

#### Back-End

![Screenshot of Back-End Coverage Report](https://user-images.githubusercontent.com/38944425/141613682-5dfa83d7-6299-432a-a4c1-946ab6ecdb05.png)

#### Front-End

![Screenshot of Front-End Coverage Report](https://user-images.githubusercontent.com/38944425/141613708-5df7ed4b-0a61-47d0-bb29-8805c8cee55f.png)