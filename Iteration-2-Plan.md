## Goals
A workable web app that displays poll questions and allows visitors to select a poll question from a list of responses. The application displays the correct number of "votes" for each choice in the selected poll question. The results are retained even if the application is restarted.


## Features

* A poll has an end date and the user can't vote after the poll has ended.
* Class Question has methods for `is_published` and `can_vote` with unit tests.
* Users can return to the polls list screen and the results whenever they want without voting
* The polls index lets visitors go directly to the poll result page.
* Improve formatting of the poll detail page and poll results page.
* If visitors enter the URL of an unpublished poll, they are directed to the polls list page.
* Sensitive configuration data is separated from the code.
* Run tests automatically.
* Automatic code coverage to measure how well unit tests cover the code.

## Milestones
* A poll has an end date.
* Users can freely see the results page and polls page without having to vote.
* Hide sensitive data from users
* Apply unit tests to the code.

## Tasks
All tasks were recorded on the [Project Board for Iteration 2](https://github.com/users/woraamy/projects/2/views/3)