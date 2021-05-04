# Routes that the user can interact with

## /
### Unprotected Home page (only unprotected route)
- This page displays a nav bar (logo, Sign In) & intro component
- Sign Up button displays modal with signup form
- Log In button displays a log in form page
### Protected Home page
- This page displays 3 components:
  - a nav bar
  - filter form
  - profile list / search results

## /profiles/:id
### Modal/hidden div
- This page displays an individual profile with associated info as a modal on top of the search results. 

## /myprofile
- Displays a modal with the logged-in user's profile info as editable

## /search?=<term/topic>
- Displays the search results based on what the user searched, which could be a topic, company name, or word in summary.