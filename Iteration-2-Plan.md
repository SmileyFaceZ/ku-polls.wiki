## Goal

The objective of this iteration is to add an end date to polls, improve the navigation and page layout, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.

## Features

1. A poll has an end date. No voting is allowed after the end date.
2. The question has two methods `is_published` and `can_vote`, and modify your views code to use these two methods.
3. Write unit tests for `is_published` and create a minimum of four unit tests for `can_vote`.
4. When voting is not allowed, redirect them to the poll index and show an error message on the index page.
5. Improve app navigation with base URL redirection and the appearance of the voting results page.
6. Sensitive configuration data is separated from code.
7. Automatic code coverage to measure how well unit tests cover the code.

## Milestone

1. Implement `end_date` attribute and related schema changes.
2. Add error handling for voting restrictions.
3. Improve app navigation and user experience.
4. To externalize data for security and portability.

## Tasks

All tasks were recorded on the [Project Board for Iteration 2](https://github.com/users/SmileyFaceZ/projects/1/views/4).
