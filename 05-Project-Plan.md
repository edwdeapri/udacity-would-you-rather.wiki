# Would You Rather... Application Project Planning

## Wireframe / Prototype

https://xd.adobe.com/view/2f221ea8-cfd5-4869-6d2c-34addcaecbc9-5913/?hints=off

## Requirements

### Views

#### Login

![Login screen for application](https://uploads.codesandbox.io/uploads/user/7edac254-d746-46cc-9d29-fbfd1d4a91e6/2eNe-udacity-would-you-rather-login.png)

* Location at root
* Form element for selecting from a list of users
* Button element for sign in
    * Routes to the Home upon submission
* A user enters an address in the address bar:
    * The user is asked to sign in
    * Redirected to requested page or Error.

#### Home

![Home screen for application](https://uploads.codesandbox.io/uploads/user/7edac254-d746-46cc-9d29-fbfd1d4a91e6/iM5H-udacity-would-you-rather-home.png)

* Location at [ / ]
* Poll Previews sorted into two listings:
    * Answered
    * Unanswered
* Button elements for selecting a listing:
    * Answered
    * Unanswered
* Unanswered listing is the default view
* Poll Previews sorted from most recent at the top to oldest at the bottom.
* Each Poll Preview will show:
    * User avatar
    * Username
    * Teaser of the scenarios
    * A view poll button that links to Poll Detail

#### Poll Detail

![Poll screen](https://uploads.codesandbox.io/uploads/user/7edac254-d746-46cc-9d29-fbfd1d4a91e6/as3J-udacity-would-you-rather-poll-details.png)

* Location at [ questions/:question_id ]
* Each Poll will show:
    * Text: “Would You Rather...”
    * User avatar who posted the polling question
    * Two scenarios that are selectable
* The user response should be recorded

![Poll results screen](https://uploads.codesandbox.io/uploads/user/7edac254-d746-46cc-9d29-fbfd1d4a91e6/E-bR-udacity-would-you-rather-poll-results.png)

* All information of an answered poll should be displayed
* The user response should be highlighted
* Each Poll Result will show:
    * The text of the scenarios
    * Selected scenario highlighted
    * Number of people who voted for each scenario
    * Percentage of people who voted for each scenario
* A user can only vote once per poll
* A user is not allowed to change their answer after they’ve voted
* The poll should appear at the top of the answered list at Home

#### Error

![Error screen](https://uploads.codesandbox.io/uploads/user/7edac254-d746-46cc-9d29-fbfd1d4a91e6/PBTl-udacity-would-you-rather-error.png)

* Show a 404 page if the user is trying to access a poll that does not exist.

#### New Poll

![New poll screen](https://uploads.codesandbox.io/uploads/user/7edac254-d746-46cc-9d29-fbfd1d4a91e6/tS8a-udacity-would-you-rather-new-poll.png)

* Location at [ /add ] 
* New Poll should show:
    * Text: “Would You Rather” 
    * Text Field elements for creating two scenarios 
    * Button element to submit
* Upon submission, a new poll should be created
* The user is redirected to the Home
* The new poll appears at the top of the unanswered listing.

#### Leaderboard

![Leaderboard view](https://uploads.codesandbox.io/uploads/user/7edac254-d746-46cc-9d29-fbfd1d4a91e6/Fbsw-udacity-would-you-rather-leaderboard.png)

* Location at [ /leaderboard ] 
* Each User Scorecard will show:
    * Username
    * User avatar
    * Number of questions the user asked
    * Number of questions the user answered
* Users should be ordered in descending order based on the sum of:
    * the number of questions asked by the user
    * the number of questions answered by the user

### Elements

#### Navigation

* Navigation is hidden until user logs in
* Link elements:
    * Home [ / ]
    * Ask a Question [ questions/:question_id ]
    * Leaderboard [ /leaderboard ]
    * Logout [ / ]
* Show username and avatar when logged in

# Components

## Presentational

### Login

* App
    * Login

### Home

* App
    * Navigation
    * Answered List
        * Poll Preview
    * Unanswered List
        * Poll Preview

### Poll Detail

* App
    * Navigation
    * Poll
    * Poll Result

### Error

* App

### New Poll

* App
    * Navigation
    * New Poll

### Leaderboard

* App
    * Navigation
    * Scorecard List
        * Scorecard

### All Components

* App
* Login
* Navigation
* Poll Preview List
* Poll Preview
* Poll
* Poll Result
* New Poll
* Scorecard List
* Scorecard

## Actions

### Login

* Get Authorized User from a list Authorized Users
* Set Authorized User

### Poll Preview List

* Get the Poll Previews

### Poll Preview

* Get a specific Poll Preview from a list of Poll Previews

### Poll

* Get a specific Poll from a list of Polls
* Get Authorized User so User can select a scenario

### Poll Result

* Get a specific Poll Result from a list of Poll Results

### New Poll

* Get Authorized User so User can create new Poll
* Set the scenarios of the new Poll

### Scorecard List

* Get the Scorecards

### Scorecard

* Get a specific Scorecard from a list of Scorecards

# Data

## Database

### Users

```
let users = {
    sarahedo: {
        id: 'sarahedo',
        name: 'Sarah Edo',
        avatarURL: ,
        answers: {
            "8xf0y6ziyjabvozdd253nd": 'optionOne',
            "6ni6ok3ym7mf1p33lnez": 'optionOne',
            "am8ehyc8byjqgar0jgpub9": 'optionTwo',
            "loxhs1bqm25b708cmbf3g": 'optionTwo'
        },
        questions: [
            '8xf0y6ziyjabvozdd253nd', 
            'am8ehyc8byjqgar0jgpub9'
        ]
    }
}
```

### Questions

```
let questions = {
    "8xf0y6ziyjabvozdd253nd": {
        id: '8xf0y6ziyjabvozdd253nd',
        author: 'sarahedo',
        timestamp: 1467166872634,
        optionOne: {
            votes: ['sarahedo'],
            text: 'have horrible short term memory',
        },
        optionTwo: {
            votes: [],
            text: 'have horrible long term memory'
        }
    }
}
```

## Store

![Diagram of the data store. Users, questions and answers data boxes resides in the Store box.](https://uploads.codesandbox.io/uploads/user/7edac254-d746-46cc-9d29-fbfd1d4a91e6/fsN9-udacity-would-you-rather-store.png)
