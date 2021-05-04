# Routes that the user can interact with

## GET /
### Unprotected Home page
- This page displays a nav bar (logo, Sign In) & intro component

## GET /
### Protected Home page
- This page displays a nav bar, filter form, search results

## GET /signup
### Sign up page
- This modal displays a signup form

## POST / signup
### Signs up user based on form info

## GET /login
### Log in form page
- This modal displays a log in form page

## POST /login
### Logs in a user based on form info

## GET /profiles
### Displays a list of all profiles
This page displays a form with which a logged-in user can craft a new post, as well as a navigation bar with login/signup, logout buttons
and a search bar.

## GET /profiles/:id
### Displays a modal with the clicked profile
- This page displays an individual profile with associated info as a modal on top of the search results.

## GET /myprofile
### Displays a modal with the logged-in user's profile info as editable

## GET /mymeetings
### As part of the profile page for a logged-in user, this section will display the sent, received and confirmed meeting requests

## GET /search?=<term/topic>
### Displays the search results based on what the user searched, which could be a topic, company name, or word in summary.