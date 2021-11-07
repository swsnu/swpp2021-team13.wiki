## Principles

1. We should not spend majority of time discussing on minor things and add nothing to our implementation.
2. We also should not focus on implementing features and turn our code base into spaghetti.
3. The specification should not make implementation unnecessarily complicated.
4. The specification should be unambiguous enough to implement.
5. If we are not sure, we should check our homework handouts ([HW3](https://github.com/swsnu/swppfall2021/tree/main/hw3), [HW4](https://github.com/swsnu/swppfall2021/tree/main/hw4)).

## Models

### `User`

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

### `UserProfile`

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

### `UserStatistics`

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

### `Problem`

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
    creator: Optional[User]
    recommender: QuerySet[User]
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

## API Overview

|Model|API|Get|Post|Put|Patch|Delete|
|-----|---|---|----|---|-----|------|
|`User`|`/api/user`    |Get list of all users|Create a new user| | | |
|      |`/api/user/:id`|Get details of specific user| |Toggle login status| | |
|      |`/api/signup/` | |Create a new user| | | |
|      |`/api/signin/` | |Sign in a user| | | |
|      |`/api/signout/`|Sign out a user| | | | |
|`UserProfile`|`/api/user/:u_id/profile`|Get profile of specific user| |Edit introduction of the user| | |
|`UserStatistics`|`/api/user/:id/statistics`|Get statistics of specific user| | | |
|`UserInventory`|`/api/user/:id/inventory/coin`      |Get the number of coins the user has| |Change the number of coins the user has| | |
|               |`/api/user/:id/inventory/decoration`|Get list of all decorations the user has|Add a new decoration| | | |
|`Problem`|`/api/problem`              |Get list of all problems|Create a new problem| | | |
|         |`/api/problem/:id`          |Get details of specific problem| |Edit info of the problem| |Delete the problem|
|         |`/api/problem/:id/recommend`|Get list of all recommenders|Add a new recommender| | |Cancel recommendation|
|`Solved`|`/api/solved`            | |Add new try with result| | | |
|        |`/api/solved/:p_id`      |Get result of specific problem| | | | |
|        |`/api/solved/:u_id/:p_id`|Get result of specific user for specific problem| |Set the result to 'correct'| | |
|`Comment`|`/api/comment`    |Get list of all comments|Create new comment| | | |
|         |`/api/comment/:id`|Get details of specific comment| |Edit content of the comment| |Delete the comment|
|`Explanation`|`/api/explanation`              |Get list of all explanation|Create new explanation| | | |
|             |`/api/explanation/:id`          |Get details of selected explanation| |Edit the explanation| |Delete the explanation|
|             |`/api/explanation/:id/recommend`|Get list of all recommenders|Add a new recommender| | |Cancel recommendation|
|`Decoration`|`/api/decorate`      |Get list of all decorations| | | | |
|            |`/api/decoration/:id`|Get details of selected decoration| | | | |
