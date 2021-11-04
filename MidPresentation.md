# ProbLoom

## Midterm Presentation Demo Plans

---

## Presentation Structure

In the first 30% of given time, we will have a presentation describing the goal of the service, the features we plan to provide, and how much we have implemented by the day of presentation. This will give the audience the background knowledge, and help them to understand what is happening in the demonstration better. Specifically, the presentation will include the followings:

- *ProbLoom* is a service which helps people to learn by creating and solving problems.
- *ProbLoom* plans to have the following features (with decreasing priority):
  1. Searching existing problems
  2. Creating and sharing problems
  3. Solving problems
  4. Interacting with problems (writing comments or explanations to problems; recommending problems or explanations)
  5. Reward system (achievements, badges, or personal page decoration)
- Due to time constraint, some of the sub-features mentioned in 4 and 5 may not be in the final product.

As of the day of presentation, we plan to implement features 1 to 3 (this may change with our progress). The following part of this document assume that we have implemented all planned features.

## Demonstration Procedure

In the remaining time, we will demonstrate our service. Since we won't be able to deploy our service by the day of presentation (according to our syllabus), we will demonstrate by running our `main` branch on the presenter's laptop.

### Preparation

Prior to the presentation, the database of the back-end will be filled with appropriate data. First, we will make at least two users (referred to as 'Dummy User' from now on), which will be provided as examples of active users. Next, we will make up to 10 dummy problems, written by Dummy Users, which only have title and tag but does not have meaningful content. These problems will be all opened to public, and will be shown when demonstrating the problem search feature. Finally, we will make two problems (one in multiple-choice problem, and one in subjective problem) which do have meaningful content. These problems will be also written by Dummy Users, opened to public, and will be shown when demonstrating problem solving feature.

### Searching Problems

We will start by signing up as a new user(referred to as 'New User' from now on). After signing in, we will land in 'Problem set search page' (check our [[Requirements and Specification]]). In 'Problem set search page', we will find a number of problems. First, we will filter the problems by tag. After showing that the problems are filtered correctly, we will briefly change the sorting criteria to the number of solved people and show the sorting works correctly. After that, we will use our search bar to search the meaningful problems we made.

### Solving Problems

After finding the meaningful problems, we will click the meaningful multiple-choice problem and go to 'Problem set detail page'. When in 'Problem set detail page', we will click 'Solve problem' button to go to 'Problem set solve page'. We will intentionally choose the wrong answer the first time to show that 'Problem set detail page' reflects the fact that the problem has not been solved. We will then click 'Solve problem' button again and choose the right answer. Then the 'Problem set detail page' will tell that the problem has been solved.

### Creating Problems

After showing problem solving feature, we will move back to 'Problem set search page', and click 'Make Problem' button. We will show the problem making process by creating a sample problem. Then we will show that our new problem shows up in our 'Problem set search page'. We will then solve our new problem. After that, the demonstration will be over. If we have more time, we will show profile pages of New User and a Dummy User.
