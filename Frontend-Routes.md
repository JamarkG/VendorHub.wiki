# Routes that the user can interact with

## /
### Unprotected Home page (only unprotected route)
- This page displays a nav bar (logo, Sign In) & intro component
### Protected Home page
- This page displays a nav bar, filter form, search results

## /signup
### Sign up page
- This modal displays a signup form

## /login
### Log in form page
- This modal displays a log in form page

## /profiles
### Displays a list of all profiles
- This page displays a form with which a logged-in user can craft a new post, as well as a navigation bar with login/signup, logout buttons
and a search bar.

## /profiles/:id
### Displays a modal with the clicked profile
- This page displays an individual profile with associated info as a modal on top of the search results. 

## /myprofile
### Displays a modal with the logged-in user's profile info as editable

## /search?=<term/topic>
### Displays the search results based on what the user searched, which could be a topic, company name, or word in summary.