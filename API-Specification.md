## Principles

1. We should not spend majority of time discussing on minor things and add nothing to our implementation.
2. We also should not focus on implementing features and turn our code base into spaghetti.
3. The specification should not make implementation unnecessarily complicated. If you think the difficulty of coding would be significantly reduced if some part of the specification is changed, submit an issue.
4. The specification should be unambiguous enough to implement. If you think some part is too ambiguous, edit this document and inform us.
5. If we are not sure, we should check our homework handouts ([HW3](https://github.com/swsnu/swppfall2021/tree/main/hw3), [HW4](https://github.com/swsnu/swppfall2021/tree/main/hw4)).

## Models

### `User`: User model

#### Fields

```python
class User:
    # Default fields, inherited from default user model
    username: str
    email: str
    password: str
    # Custom fields
    session_key: str
    # Automatically generated properties
    profile: UserProfile
    statistics: UserStatistics
    inventory: UserInventory
```

#### Constraints

- There should be one user named '[deleted]', which should be used as a placeholder user if the author of some content is deleted. [Django documentation](https://docs.djangoproject.com/en/3.2/ref/models/fields/#django.db.models.SET) has an example code about how to do that.
  > #### Note
  > The username of this user does not follow the constraint, since it contains disallowed characters.

- `username` should be at least 3 characters long and at most 150 characters long.

- `username` may contain alphanumeric, _, @, +, . and - characters. In other words, `username` should match the following regular expression:
  ```regexp
  /^[A-Za-z0-9_@+.-]+$/
  ```

- `email` should match the following regular expression:
  ```regexp
  /^[a-zA-Z0-9.!#$%&'*+\/=?^_`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(?:\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)*$/
  ```
  > #### Note
  > The above regular expression is from the [HTML standard](https://html.spec.whatwg.org/multipage/input.html#valid-e-mail-address).

- `password` should be at least 8 characters long and at most 150 characters long.

- `session_key` should be set to client's session key when client signs in.

- `session_key` should be empty after account creation, and when client signs out.
  > #### Note
  > `session_key` can be not empty even after the client is offline, since user can just close the browser without signing out.

- `profile` should not be empty.

- `statistics` should not be empty.

- `inventory` should not be empty.

---

### `UserProfile`: User profile model

#### Fields

```python
class UserProfile:
    # Custom fields
    user: User
    introduction: str
```

#### Constraints

- `user` should be set to the corresponding user when the user signs up.

- `introduction` should be at most 2000 characters long.

---

### `UserStatistics`: User statistics model

```python
class UserStatistics:
    # Custom fields
    user: User
    date: DateTime
    last_active: Date
    # Automatically generated properties
    created_problems: QuerySet[Problem]
    solved_problems: QuerySet[Problem]
    recommended_problems: QuerySet[Problem]
    created_explanations: QuerySet[Explanation]
    recommended_explanations: QuerySet[Explanation]
```

#### Constraints

- `user` should be set to the corresponding user when the user signs up.

- `date` should be set to current time when the user signs up.

- `last_active` should be set to current date when the user signs in.

## Not implemented models

> #### Warning
> The following section contains not implemented models. Specifications may change more frequently.

### `Problem`: Problem model

#### Fields

```python
class Problem:
    class ProblemType(TextChoices):
        MULTIPLE_CHOICE = 'M', 'Multiple-Choice'
        SUBJECTIVE = 'S', 'Subjective'
    # Custom fields
    title: str
    date: DateTime
    type: str
    tag: str
    difficulty: int
    content: str
    solution: str
    creator: Optional[UserStatistics]
    recommender: QuerySet[UserStatistics]
```

#### Constraints

- `title` should be at most 100 characters long.

- `date` should be set to current time when the problem is created.

- `type` should be `Problem.ProblemType.MULTIPLE_CHOICE` if the problem is multiple-choice, or `Problem.ProblemType.SUBJECTIVE` if the problem is subjective.

- `tag` should not contain any whitespace.

- `difficulty` should be between 1 and 5 (inclusive).

- `content` should be at most 1000 characters long.

- `solution` should be at most 1000 characters long.

- `creator` should be set to the creator of the problem when the problem is created.

- `creator` should be set to the placeholder user '[deleted]' when the author is deleted.

---

### `Solved`: Solved status model

#### Fields

```python
class Solved:
    solver: UserStatistics
    problem: Problem
    last_tried: DateTime
    result: bool
```

#### Constraint

- There should not be multiple `Solved` instances with identical `solver` and `problem`.

- `solver` should be set to the corresponding user when the user submits a solution to the problem for the first time.

- `problem` should be set to the corresponding problem when the user submits a solution to the problem for the first time.

- `last_tried` should be set to current time when the user submits a solution to the problem.

- `result` should be set to `False` if user submits a solution to the problem for the first time, and the solution is wrong.

- `result` should be set to `True` if user submits a correct solution to the problem.

## API Overview

> #### Note
> Data is exchanged in JSON format.

|Model|URL|Get|Post|Put|Patch|Delete|
|-----|---|---|----|---|-----|------|
|`User`|`/api/signup/` | |Create a new user| | | |
|      |`/api/signin/` | |Sign in a user| | | |
|      |`/api/signout/`|Sign out a user| | | | |
|`UserProfile`|`/api/user/:u_id/profile/`|Get profile of specific user| |Edit introduction of the user| | |
|`UserStatistics`|`/api/user/:id/statistics/`|Get statistics of specific user| | | |
|`UserInventory`|`/api/user/:u_id/inventory/coin/`      |Get the number of coins the user has| |Change the number of coins the user has| | |
|               |`/api/user/:u_id/inventory/decoration/`|Get list of all decorations the user has|Add a new decoration| | | |
|`Problem`|`/api/problem/`                |Get list of all problems|Create a new problem| | | |
|         |`/api/problem/:p_id/`          |Get details of specific problem| |Edit info of the problem| |Delete the problem|
|         |`/api/problem/:p_id/recommend/`|Get list of all recommenders|Add a new recommender| | |Cancel recommendation|
|`Solved`|`/api/solved/`            | |Add new try with result| | | |
|        |`/api/solved/:p_id/`      |Get result of specific problem| | | | |
|        |`/api/solved/:u_id/:p_id/`|Get result of specific user for specific problem| |Set the result to 'correct'| | |
|`Comment`|`/api/comment/`      |Get list of all comments|Create new comment| | | |
|         |`/api/comment/:c_id/`|Get details of specific comment| |Edit content of the comment| |Delete the comment|
|`Explanation`|`/api/explanation/`  |Get list of all explanation|Create new explanation| | | |
|             |`/api/explanation/:e_id/`          |Get details of selected explanation| |Edit the explanation| |Delete the explanation|
|             |`/api/explanation/:e_id/recommend/`|Get list of all recommenders|Add a new recommender| | |Cancel recommendation|
|`Decoration`|`/api/decoration/`        |Get list of all decorations| | | | |
|            |`/api/decoration/:d_id/`|Get details of selected decoration| | | | |

Any requests to `/api/*` not matching the above URLs should be responded with `404 (Not Found)`.

If an anonymous user sends a request which requires sign-in, the request should be responded with `302 (Found)` with `Location` set to `/api/signin/`. After receiving this response, the front-end is recommended to redirect the client (with or without alerting) to the sign-in page.

Requests to `/api/*` matching one of the above URL but with an unsupported method should be responded with `405 (Method Not Allowed)`. If all APIs regarding the URL requires sign-in, `302 (Found)` response is also allowed.

## List of methods

### `signUp`: Create a new user

#### How to use

Send a `POST` request to `/api/signup/` with the following data:
```typescript
interface SignUpRequest {
  username: string;
  email: string;
  password: string;
}
```

#### Behavior

If `username`, `email`, and `password` follows the constraints of the corresponding fields of `User`, and there is no user whose username is `username`, create a new `User`. `UserProfile` and `UserStatistics` must be also created. After creating a new user, respond with `201 (CREATED)` and the following data:
```typescript
interface SignUpResponse201 {
  id: int;
  username: string;
  email: string;
}
```

If any of `username`, `email`, or `password` does not follow the constraints of the corresponding fields of `User`, respond with `400 Bad Request`.

If there is a user whose username matches the given `username`, respond with `200 (OK)` and the following data:
```typescript
interface SignUpResponseFailure {
  id: 'FAILURE';
  cause: 'DUPLICATE_USERNAME';
}
```

---

### `signIn`: Sign in a user

#### How to use

Send a `POST` request to `/api/signin/` with the following data:
```typescript
interface SignInRequest {
  username: string;
  password: string;
}
```

#### Behavior

If `username` and `password` follows the constraints of the corresponding fields of `User`, try to authenticate with the given information. Then, respond with `200 (OK)` with the following data:
```typescript
interface SignInResponse {
  result: 'SUCCESS' | 'FAILURE';
}
```
`result` should be `'SUCCESS'` if a user is authenticated, and `'FAILURE'` otherwise. In other words, `result` should be `'FAILURE'` if either `username` or `password` is incorrect.

If any of `username` or `password` does not follow the constraints of the corresponding fields of `User`, respond with `400 (Bad Request)`.

---

### `signOut`: Sign out a user

#### How to use

Send a `GET` request to `/api/signout/`.

#### Behavior

If a user was signed in, sign the user out. Then, respond with '200 (OK)' and the following data:
```typescript
interface SignOutResponse {
  result: 'SUCCESS' | 'FAILURE';
}
```
`result` should be `'SUCCESS'` if the user was signed in (therefore the server was able to sign the user out) and `'FAILURE'` otherwise.

---

### `getUserProfile`: Get profile of specific user

#### How to use

Send a `GET` request to `/api/user/:u_id/profile/`.

#### Behavior

If a user with id `u_id` exists, respond with `200 (OK)` and the following data:
```typescript
interface GetUserProfileResponse {
  introduction: string;
}
```

If a user with id `u_id` does not exist, respond with `404 (Not Found)`.

---

### `updateUserIntroduction`: Edit introduction of the user

#### How to use

Send a `PUT` request to `/api/user/:u_id/profile/` with the following data:
```typescript
interface UpdateUserIntroductionRequest {
   introduction: string;
}
```

#### Behavior

If a user with id `u_id` exists and `introduction` follows the constraints of the corresponding field of `UserProfile`, update the introduction and respond with `200 (OK)`.

If a user with id `u_id` does not exist, respond with `404 (Not Found)`.

If a user with id `u_id` exists but `introduction` does not follow the constraints of the corresponding field of `UserProfile`, respond with `400 (Bad Request)`.

---

### `getUserStatistics`: Get statistics of specific user

#### How to use

Send a `GET` request to `/api/user/:u_id/statistics/`.

#### Behavior

If a user with id `u_id` exists, respond with `200 (OK)` and the following data:
```typescript
interface GetUserStatisticsResponse {
  lastActiveDays: number;
}
```
`lastActiveDays` equals to the number of days since the user's last sign-in. It can be calculated using the following code:
```python
last_active_days = (datetime.date.today() - UserStatistics.objects.get(pk=u_id).last_active).days
```

If a user with id `u_id` does not exist, respond with `404 (Not Found)`.
