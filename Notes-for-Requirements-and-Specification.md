# Changelog

- Removed `<br>`s between paragraphs

- Unified quotation to single quotation mark(`'`)

- Prefixes to the followings were quoted:
  - page
  - button
    - Exceptions: confirm button, cancel button, page button
  - drop-down
  - tab

- Removed HTML tag names and JavaScript function names (maybe system design)

- Feature is now `<h3>` instead of `<h4>` and include feature name in one line

- Restructured user stories so that one user story can contain multiple scenarios

- All user stories now have 'Actor' section
  - 'Registered user' is 'User' who has signed up to ProbLoom
  - 'Problem creator' is 'Registered user' who creates problems
  - 'Problem solver' is 'Registered user' who solves problems
  - 'Decorator' is 'Registered user' who decorates their city

- 'Acceptance Test' section is now `<ol>` of tests where each test contains `<ul>` of statements
  - 'Acceptance Test' is named 'Acceptance Tests' if the section contains multiple tests (may need to change)

- User stories for Sprint 3 and onward are now under 'User Stories of the Future' section

- Removed grading guidelines

- In 'Competitive Landscape':
  - Changed 'Stackoverflow' to 'Stack Overflow'

- In 'Sign up' feature:
  - Moved sign-up UI sketch to above Acceptance Test

- In 'Make problem set' feature:
  - Moved UI sketch to between Scenario & Acceptance Test

- Changed 'storage' and 'store' to 'inventory' and 'shop

- Adjusted progress bar to current state

- In 'View user profile' feature:
  - Broke down into three parts, 'view user profile summary', 'edit user profile summary', 'view user profile statistics'
  - 'access profile page scenario' is assigned to sprint 3

# List of names

- Pages
  - Navigation bar
    - Drop-down: \<*username*\>
      - Button: view profile
  - 1\. Welcome
    - Button: sign up
    - Button: sign in
  - 1\. Sign in
  - 2\. Sign up
  - 3\. Profile
    - Tab: summary
      - Button: edit introduction
      - Button: write an introduction
  - 5\. Problem set create
  - 4\. Problem set search
    - Button: make problem
    - Drop-down: detail
      - Field
        - Option: title + content (default)
        - Option: title
        - Option: content
      - Field
        - Option: open (default)
        - Option: own
    - Button: search
    - Button: tag
    - Drop-down: sort
      - Option: date (default)
      - Option: solved person
      - Option: recommendations
  - 6\. Problem set detail
    - Button: solve problem
    - Button: back
    - Button: comment
    - Button: edit prop
    - Button: delete prop
    - Button: explanations
    - Button: write an explanation
    - Problem State: unsolved
    - Problem State: incorrect
    - Problem State: correct
  - 8\. Problem set edit
    - Button: edit
  - 7\. Problem set solve
    - Button: submit
    - Button: back to problem detail page
  - 10\. Problem set write explanation
    - Button: submit
    - Button: back to problem detail page
  - 9\. Problem set explanation list
    - Field: sort
      - Option: latest (default)
      - Option: recommendations
    - Button: recommend
    - Button: cancel recommendation
    - Button: back to problem detail page
  - 11\. Decorate
    - Button: storage
  - 12\. Storage
    - Field: sort
      - Option: latest (default)
      - Option: alphabetical
    - Button: store
  - 13\. Store
    - Field: sort
      - Option: latest (default)
      - Option: alphabetical
